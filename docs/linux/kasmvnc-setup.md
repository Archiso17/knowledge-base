# Run once to set the password

## Overview

You can expose the Kali Linux desktop in a browser‑compatible way by running a Web‑socket VNC server (KasmVNC).  
KasmVNC sits on top of a normal VNC server, converts the VNC traffic to WebSockets and serves an HTML page that any modern browser can open (no Java client, no plug‑in).

The guide below assumes:

- Kali Linux is running as a VM on ESXi (no vCenter access for the end‑user).
- You have root (or a sudo‑enabled) account on the Kali VM.
- The VM has a static IP address on your internal network (e.g. `10.0.0.25`).
- You want a single click GUI access via `http://<IP>:<port>` (or HTTPS).

---

## 1. Prepare the Kali VM

### 1.1. Update & upgrade

```bash
sudo apt update && sudo apt full-upgrade -y
```

### 1.2. Install a desktop environment (if you don’t already have one)

Kali ships with XFCE by default, but if you stripped it down you can reinstall:

```bash
sudo apt install -y kali-desktop-xfce
```

_If you prefer GNOME, replace the package above with `kali-desktop-gnome`._

### 1.3. Install basic X utilities

```bash
sudo apt install -y xauth xorg x11-utils
```

> Why? `xauth` is needed for the VNC server to start a proper _X session_.

---

## 2. Install a “classic” VNC server (x11vnc)

KasmVNC uses a regular VNC server underneath, so we’ll set up x11vnc first.

```bash
sudo apt install -y x11vnc xvfb
```

### 2.1. Create a VNC password (hashed for the VNC server)

```bash
# Run once to set the password
sudo x11vnc -storepasswd
# You’ll be asked for a password and to confirm it.
# The hash is saved in ~/.vnc/passwd
```

> Tip – use a strong password (≥12 characters) because VNC (unless tunneled) is not encrypted.

### 2.2. Test the VNC server locally

```bash
# start a virtual X display on :0 (if your VM already has a display, you can drop this)
xvfb-run x11vnc -nopw -display :0 -xkb -forever -desktop "KaliVM" -auth guess &
```

Now from another machine (or the host) you can connect with a VNC client to `http://<Kali-IP>:5900`.  
If this works, move on to the KasmVNC wrapper. If not, make sure:

- The VM’s firewall allows TCP 5900 (`sudo ufw allow 5900` or `iptables` rule).
- The desktop environment can start on the virtual X server.

---

## 3. Install KasmVNC (Web‑socket VNC)

### 3.1. Install dependencies

```bash
sudo apt install -y python3-pip python3-setuptools python3-wheel \
                    python3-venv python3-dev git
```

### 3.2. Clone the KasmVNC repo

```bash
git clone https://github.com/kasmvnc/kasmvnc.git
cd kasmvnc
```

### 3.3. Install the Python package in an isolated virtualenv

```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install .       # installs the kasmvnc module itself
```

> Why a venv? Keeps the KasmVNC dependencies isolated from the rest of the system and works nicely on Kali’s rolling release.

### 3.4. Verify the module can start

```bash
kasmvnc --help
```

You should see the command‑line help output.

---

## 4. Configure KasmVNC

### 4.1. Basic configuration file (`kasmvnc.conf`)

Create a config file in the same directory (or `/etc/kasmvnc/kasmvnc.conf` for a system‑wide install).

```bash
cat > kasmvnc.conf <<'EOF'
[server]
# Port on which KasmVNC will listen (WebSocket)
listen = 6080
# Optional: use HTTPS (requires cert/key)
# ssl_cert = /etc/ssl/certs/kasmvnc.pem
# ssl_key  = /etc/ssl/private/kasmvnc.key

[auth]
# Authentication method: "none", "password", "ssh"
method = password
# Password for browser log‑in (separate from VNC password)
# You can generate a bcrypt hash with `python3 -c "from passlib.hash import bcrypt; print(bcrypt.hash('MySecretPass'))"`
password_hash = $2b$12$K2T8gR9c5cR6lFzG6iJ1WeKqS2nU1l6H6Jz8h5p2Vj4c1T3GxWwq

[vnc]
# underlying VNC server command (x11vnc we set up earlier)
command = /usr/bin/x11vnc -display :0 -nopw -forever -shared -tightjpeg
# VNC port (usually 5900). KasmVNC will forward to this locally.
port = 5900
EOF
```

> Explanation
> 
> - `listen = 6080` – users will open `http://<IP>:6080` in their browsers.
> - `method = password` – a simple username‑/password login screen is shown; you can also set `method = none` (no login) or `ssh` (SSH‑key login).
> - `command` – the same command you used to test `x11vnc`.

### 4.2. Generate the password hash (if you want a custom one)

```bash
python3 -c "from passlib.hash import bcrypt; print(bcrypt.hash('MyVeryStrongPass'))"
# copy the output (it starts with $2b$) and replace the `password_hash` line above.
```

### 4.3. (Optional) Enable HTTPS

If you expose the service to the internet or want to avoid clear‑text authentication, create a self‑signed cert _or_ obtain a free Let's Encrypt certificate.

```bash
# Self‑signed example
sudo openssl req -x509 -newkey rsa:4096 -sha256 -days 365 \
    -nodes -keyout /etc/ssl/private/kasmvnc.key \
    -out    /etc/ssl/certs/kasmvnc.pem \
    -subj "/CN=kasmvnc.local"

# Then edit the config:
# ssl_cert = /etc/ssl/certs/kasmvnc.pem
# ssl_key  = /etc/ssl/private/kasmvnc.key
```

---

## 5. Create a Systemd service (so KasmVNC starts on boot)

```bash
sudo cat > /etc/systemd/system/kasmvnc.service <<'EOF'
[Unit]
Description=KasmVNC – Websocket VNC server for Kali
After=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/root/kasmvnc               # adjust if you cloned elsewhere
Environment="PATH=/root/kasmvnc/venv/bin:/usr/bin:/bin"
ExecStart=/root/kasmvnc/venv/bin/kasmvnc -c /root/kasmvnc/kasmvnc.conf
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
```

> Replace `/root/kasmvnc` with the absolute path where you cloned the repo.

Now enable & start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kasmvnc.service
```

Check status:

```bash
sudo systemctl status kasmvnc.service
```

You should see something like:

```
Active: active (running) since ...
...
Listening on 0.0.0.0:6080
```

---

## 6. Open the firewall (if the VM uses `ufw` or iptables)

```bash
# If UFW is enabled
sudo ufw allow 6080/tcp   # web‑socket port
sudo ufw allow 5900/tcp   # underlying VNC (optional – only needed for local traffic)

# If you use HTTPS on 443 instead of 6080:
# sudo ufw allow 443/tcp
```

### Verify with `ss` or `netstat`

```bash
sudo ss -tlnp | grep -E '5900|6080'
```

You should see both ports listening on `0.0.0.0` (all interfaces).

---

## 7. Access the GUI from a remote client

### 7.1. Direct browser access (HTTP)

Open a browser on any machine that can reach the Kali IP and point to:

```
http://<KALI_IP>:6080
```

- You will be prompted for a login screen (user = “user” by default, password = <your-password> `password_hash`).
- After logging in, the browser loads a lightweight HTML page that opens a WebSocket to the VNC server and streams the desktop.

### 7.2. Secure (HTTPS) access

If you configured SSL (`ssl_cert`/`ssl_key`):

```
https://<KALI_IP>:6080
```

Tip: Browsers will complain about a self‑signed cert; add an exception or install your own CA‑signed cert.

### 7.3. Using a regular VNC client (optional)

If a user prefers a native VNC client instead of a browser, they can still connect to the classic VNC port:

```
<IP>:5900
```

The advantage of KasmVNC is that the same endpoint works for any browser without any client‑side software.

---

## 8. Security Hardening (Recommended)

|Step|Reason|How|
|---|---|---|
|SSH tunnel|VNC traffic (5900) is unencrypted.|From a client: `ssh -L 5900:localhost:5900 user@<Kali>` then point a VNC client to `localhost:5900`.|
|Firewall restriction|Prevent random internet scans from hitting port 6080.|`sudo ufw allow from 10.0.0.0/24 to any port 6080` (replace with your trusted network).|
|Fail2ban|Rate‑limit repeated login attempts on the KasmVNC password page.|Install `sudo apt install fail2ban`, then add a filter for the logs in `~/.kasmvnc/`.|
|Separate VNC password|x11vnc still asks for its own password; you can disable it (`-nopw`) because KasmVNC handles auth.|Already done in the `command` line (`-nopw`).|
|TLS certificates from a trusted CA|Avoid “untrusted” warnings in browsers.|Use Certbot (`sudo apt install certbot python3‑certbot-nginx`) and get a cert for a DNS name that resolves to the VM’s IP.|
|Run as non‑root|Minimises impact if the VNC server is compromised.|Create a dedicated user, e.g., `kasmvnc`. Give it ownership of the VNC password file, and modify the systemd unit `User=kasmvnc`.|

---

## 9. Troubleshooting Cheat‑Sheet

|Symptom|Diagnosis|Fix|
|---|---|---|
|Page never loads / “Connecting…”|Port 6080 blocked.|`sudo ufw status`, add rule, or open `iptables`.|
|`403 Forbidden` or “Invalid credentials”|Password hash mismatch or auth method mis‑configured.|Re‑generate hash with `passlib`.|
|Black screen after login|Underlying VNC server failed to start (missing X display).|Ensure `xvfb-run` or a real display is running: `ps -ef|
|High latency / choppy drawing|VNC bandwidth limited, JPEG compression disabled.|Add `-tightjpeg` to x11vnc command or use `-quality 80`.|
|Browser reports “Mixed content”|Using HTTP UI but HTTPS resources.|Either serve everything over HTTP or enable HTTPS for KasmVNC.|
|Server crashes after a while|OOM (out of memory) in a small VM.|Allocate at least 2 GB RAM for a comfortable XFCE session; monitor via `top`.|

---

## 10. Full Script (One‑shot installation)

If you want to automate the whole process on a fresh Kali VM, save the following as `install_kasmvnc.sh`, make it executable, and run it as root (`sudo ./install_kasmvnc.sh`). Adjust the `KASTM_PASSWORD` variable.

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==============================
# Variables – edit as needed
# ==============================
KVM_IP="10.0.0.25"          # your VM IP (used later in instructions)
WEB_PORT=6080              # port for browser access
VNC_PORT=5900              # internal VNC port
KASM_PASSWORD="<your-password>"
VNC_PASSWORD="<your-password>"  # password for x11vnc (won’t be asked after we use -nopw)
# ==============================

# 1. Update system & install desktop
apt update && apt full-upgrade -y
apt install -y kali-desktop-xfce x11vnc xvfb \
               python3-pip python3-venv python3-dev git ufw

# 2. Set VNC password (stored in ~/.vnc/passwd)
x11vnc -storepasswd <<<"$VNC_PASSWORD"$'\n'"$VNC_PASSWORD"$'\n' $HOME/.vnc/passwd
chmod 600 $HOME/.vnc/passwd

# 3. Test VNC locally (optional)
# xvfb-run x11vnc -nopw -display :0 -forever -shared -tightjpeg &

# 4. Install KasmVNC
git clone https://github.com/kasmvnc/kasmvnc.git /opt/kasmvnc
cd /opt/kasmvnc
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install .

# 5. Generate password hash for KasmVNC login page
KASM_HASH=$(python3 - <<'PY'
from passlib.hash import bcrypt
import sys, os
print(bcrypt.hash(os.getenv('KASM_PASS')))
PY
)
export KASM_PASS="${KASM_PASSWORD}"
# 6. Create config
cat > /opt/kasmvnc/kasmvnc.conf <<EOF
[server]
listen = ${WEB_PORT}

[auth]
method = password
password_hash = ${KASM_HASH}

[vnc]
command = /usr/bin/x11vnc -display :0 -nopw -forever -shared -tightjpeg
port = ${VNC_PORT}
EOF

# 7. Systemd service
cat > /etc/systemd/system/kasmvnc.service <<'EOF'
[Unit]
Description=KasmVNC – Websocket VNC server
After=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/kasmvnc
Environment="PATH=/opt/kasmvnc/venv/bin:/usr/bin:/bin"
ExecStart=/opt/kasmvnc/venv/bin/kasmvnc -c /opt/kasmvnc/kasmvnc.conf
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable --now kasmvnc.service

# 8. Open firewall
ufw allow ${WEB_PORT}/tcp
ufw allow ${VNC_PORT}/tcp

# 9. Show final access info
cat <<INFO

-------------------------------------------------
+   KasmVNC is now running
+   Access it with any browser at:
+   http://$KVM_IP:$WEB_PORT
+   Login user: user
+   Login password: <your-password>
+   (you can change the config if you want
+    a different username)
-------------------------------------------------
INFO
```

> Run it: `sudo bash install_kasmvnc.sh`  
> After the script finishes, open a browser and go to `http://10.0.0.25:6080`. You’ll see the login screen; enter user and the password you set (`MyVeryStrongPass`). The Kali XFCE desktop will appear inside the page.

---

## 11. What you’ve achieved

|What you needed|What you now have|
|---|---|
|CLI‑only access via SSH|Full X11 desktop reachable from _any_ web browser (no VPN, no heavy client software).|
|Kali VM only visible in vCenter|Everyone with network reachability to the VM’s IP can open a web page and get a remote desktop.|
|Encrypted traffic (optional)|You can run it over HTTPS or tunnel the V*_|
