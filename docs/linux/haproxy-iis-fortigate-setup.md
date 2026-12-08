# HAProxy → IIS (2 sites) behind FortiGate — Setup Note

## Topology

```
Internet → FortiGate (VIP port-fwd 80/443) → HAProxy (RHEL/CentOS) → IIS (Windows, 2 sites on :80)
```

- **Two domains** → HAProxy routes by `Host:` header / SNI
- **SSL terminated at HAProxy** → HAProxy holds the Let's Encrypt certs, talks plain HTTP to IIS
- **IIS listens on port 80 only** → backend servers are `http://<IIS_IP>:80`
- One public IP on FortiGate, only ports 80/443 forwarded → host-based routing is the only way to split the two sites

---

## 1. Final `haproxy.cfg` (RHEL paths)

```haproxy
global
    log         127.0.0.1:514 local0
    chroot      /var/lib/haproxy
    stats socket /run/haproxy/admin.sock mode 660 level admin expose-fd listeners
    stats timeout 30s
    user        haproxy
    group       haproxy
    daemon

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5s
    timeout client  50s
    timeout server  50s

# ---------- HTTP (port 80) ----------
frontend fe_http
    bind *:80

    # Let's Encrypt challenge must reach certbot, not a backend
    acl acme path_beg /.well-known/acme-challenge/
    use_backend be_acme if acme

    # Redirect all real traffic to HTTPS
    redirect scheme https code 301 if !{ ssl_fc }

    use_backend be_site1 if { hdr(host) -i SITE1_DOMAIN }
    use_backend be_site2 if { hdr(host) -i SITE2_DOMAIN }
    default_backend be_site1

# ---------- HTTPS (port 443, SSL offloaded at HAProxy) ----------
frontend fe_https
    bind *:443 ssl crt /etc/haproxy/certs/
    http-request set-header X-Forwarded-Proto https
    use_backend be_site1 if { hdr(host) -i SITE1_DOMAIN }
    use_backend be_site2 if { hdr(host) -i SITE2_DOMAIN }
    default_backend be_site1

# ---------- Let's Encrypt file server (localhost) ----------
backend be_acme
    server acme 127.0.0.1:8888

# ---------- IIS backends (port 80 only) ----------
backend be_site1
    server iis_site1 IIS_INTERNAL_IP:80 check

backend be_site2
    server iis_site2 IIS_INTERNAL_IP:80 check
```

> Replace `SITE1_DOMAIN`, `SITE2_DOMAIN`, `IIS_INTERNAL_IP`.
> (e.g. `app1.example.com`, `app2.example.com`, `10.0.0.20`)

---

## 2. Install HAProxy + certbot (RHEL)

```bash
dnf install -y epel-release
dnf install -y haproxy certbot
systemctl enable --now haproxy
```

---

## 3. ACME challenge shim (so certbot works while port 80 is taken by HAProxy)

HAProxy can't serve files, so point the challenge at a tiny local web server:

```bash
mkdir -p /var/www/letsencrypt
# Serve it on 8888 (HAProxy forwards /.well-known/acme-challenge here)
cat > /etc/systemd/system/acme-shim.service <<'EOF'
[Unit]
Description=ACME challenge file server
After=network.target

[Service]
ExecStart=/usr/bin/python3 -m http.server 8888 --directory /var/www/letsencrypt
Restart=always

[Install]
WantedBy=multi-user.target
EOF

systemctl enable --now acme-shim
```

---

## 4. Issue the Let's Encrypt certs (per domain)

```bash
certbot certonly --webroot -w /var/www/letsencrypt -d SITE1_DOMAIN
certbot certonly --webroot -w /var/www/letsencrypt -d SITE2_DOMAIN
```

This writes to `/etc/letsencrypt/live/SITE1_DOMAIN/` and `.../SITE2_DOMAIN/`.

---

## 5. Combine cert + key into HAProxy PEM format

HAProxy needs **fullchain + private key** in one file:

```bash
mkdir -p /etc/haproxy/certs
cat /etc/letsencrypt/live/SITE1_DOMAIN/fullchain.pem \
    /etc/letsencrypt/live/SITE1_DOMAIN/privkey.pem \
    > /etc/haproxy/certs/SITE1_DOMAIN.pem

cat /etc/letsencrypt/live/SITE2_DOMAIN/fullchain.pem \
    /etc/letsencrypt/live/SITE2_DOMAIN/privkey.pem \
    > /etc/haproxy/certs/SITE2_DOMAIN.pem

chmod 600 /etc/haproxy/certs/*.pem
```

---

## 6. Auto-renew hook (re-combines + reloads HAProxy)

Create `/etc/letsencrypt/renewal-hooks/deploy/50-haproxy.sh`:

```bash
#!/bin/bash
set -e
for d in SITE1_DOMAIN SITE2_DOMAIN; do
  cat /etc/letsencrypt/live/$d/fullchain.pem \
      /etc/letsencrypt/live/$d/privkey.pem \
      > /etc/haproxy/certs/$d.pem
done
systemctl reload haproxy
chmod 600 /etc/haproxy/certs/*.pem
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/50-haproxy.sh
```

---

## 7. Validate & reload

```bash
haproxy -c -f /etc/haproxy/haproxy.cfg   # syntax check
systemctl reload haproxy                  # or: systemctl restart haproxy
```

---

## 8. FortiGate + DNS (recap)

- **DNS:** both `SITE1_DOMAIN` and `SITE2_DOMAIN` → FortiGate **public** IP (A records).
- **FortiGate VIP:** `wan:80 → HAPROXY_IP:80` and `wan:443 → HAPROXY_IP:443`.
- **Firewall policy:** `wan → (HAProxy interface)` allowing tcp/80 and tcp/443.
- **IIS:** each site bound to `*:80` on the Windows server; no cert needed there since HAProxy does SSL.

---

## Notes / TODO

- Send actual `SITE1_DOMAIN`, `SITE2_DOMAIN`, `IIS_INTERNAL_IP` to generate a values-filled config.
- Optional extras not yet added:
  - HAProxy **stats page** (watch backend health from a browser)
  - **HSTS header** on the HTTPS frontend
