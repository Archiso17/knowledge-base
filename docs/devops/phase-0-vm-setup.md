# Phase 0   VM Setup

| VM          | Name            | IP             |
| ----------- | --------------- | -------------- |
| Web (NGINX) | `lab-web-01`    | 17.18.19.29/24 |
| App         | `lab-app-01`    | 17.18.19.30/24 |
| DB          | `lab-db-01`     | host           |
| Monitoring  | `lab-mon-01`    | 17.18.19.31/24 |
| DevOps      | `lab-devops-01` | 17.18.19.32/24 |

---

---
# Phase 0   VM Setup

### 📦 Recommended Specs (balanced for laptop)

| Component | Value                         |
| --------- | ----------------------------- |
| OS        | AlmaLinux 9 Minimal ISO       |
| CPU       | 2 vCPU                        |
| RAM       | 2 GB (min) / 4 GB (ideal)     |
| Disk      | 20 GB (thin provisioned)      |
| Network   | NAT (start) → later Host-only |
| Firmware  | BIOS (default OK)             |

---

## 🔄 Update system

```bash
dnf update -y
```

---

## 🔧 Install basic tools

```bash
dnf install -y vim curl wget net-tools bash-completion
```

---

## 🧠 Set hostname 

```bash
IP=$(hostname -I | awk '{print $1}')
case "${IP}" in
  "17.18.19.29") hostnamectl set-hostname "lab-web-01" ;;
  "17.18.19.30") hostnamectl set-hostname "lab-app-01" ;;
  "17.18.19.31") hostnamectl set-hostname "lab-mon-01" ;;
  "17.18.19.32") hostnamectl set-hostname "lab-devops-01" ;;
  *) echo "No more host available" ;;
esac

```

---

## 🌐 Enable networking tools

```bash
nmcli con show
```

---

## 🔐 SSH basic setup

Edit:

```bash
vim /etc/ssh/sshd_config
```

Change:

```bash
PermitRootLogin no
PasswordAuthentication yes
```

Restart:

```bash
systemctl restart sshd
```

---

## 🔥 Firewall basic

```bash
firewall-cmd --add-service=ssh --permanent
firewall-cmd --reload
```

---

## ⏱️ Time sync

```bash
timedatectl set-timezone Asia/Kathmandu
timedatectl set-ntp true
```

---

# 🧬 6. CLEAN TEMPLATE (VERY IMPORTANT)

Before cloning:

```bash
# Remove machine-specific data
rm -f /etc/ssh/ssh_host_*
truncate -s 0 /etc/machine-id

# Regenerate later on boot
```

---

# 🔥 7. AFTER CLONING (MANDATORY FIX)

On each VM:

```bash
# Regenerate machine ID
systemd-machine-id-setup

# Regenerate SSH keys
ssh-keygen -A
```

---

## Assign static IP:

```bash
nmcli con mod ens33 ipv4.addresses 192.168.56.10/24
nmcli con mod ens33 ipv4.method manual
nmcli con up ens33
```

---

## Update host files:
```shell
cat <<EOF | tea -a /etc/hosts
17.18.19.29    lab-web-01
17.18.19.30    lab-app-01
17.18.19.31    lab-mon-01
17.18.19.32    lab-devops-01
EOF
```
