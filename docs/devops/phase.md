
---
# Phase

## 🏗️ PHASE 0 — LAB SETUP (Your “Data Center”)

Before learning anything, you build your own environment.

### 🎯 Goal

Simulate a real company infrastructure on your laptop.

### 🧪 Setup

- Hypervisor: VMware / VirtualBox
    
- OS: AlmaLinux 9 (multiple VMs)
    

### 🖥️ Machines

- `node1` → Web Server (NGINX)
    
- `node2` → App Server (Tomcat / Node.js)
    
- `node3` → Database Server (MySQL/MariaDB)
    
- `node4` → Monitoring (ELK / Prometheus)
    
- `node5` → DevOps (Jenkins + Docker)
    

### 🔧 Tasks

- Install AlmaLinux minimal
    
- Configure static IP
    
- Set hostname
    
- Enable SSH
    

### 💻 Practice

```bash
hostnamectl set-hostname node1
nmcli con mod ens33 ipv4.addresses 192.168.1.10/24
nmcli con up ens33
```

---

# 🐧 PHASE 1 — CORE LINUX (FOUNDATION)

> If you skip this, everything later will break.

## Topics

- File system hierarchy
    
- Permissions (VERY important)
    
- Users & groups
    
- Process management
    
- Package management (`dnf`)
    
- Systemd services
    

### 🔥 Real Task

“You joined a company and got a Linux server. Secure and prepare it.”

### 🧪 Exercises

- Create users with restricted access
    
- Set directory permissions for shared team
    
- Kill runaway processes
    
- Analyze logs
    

```bash
chmod 750 /project
chown user1:devteam /project
ps aux | grep java
kill -9 <PID>
```

---

# 🌐 PHASE 2 — NETWORKING (REAL ADMIN LEVEL)

## Topics

- IP, DNS, routing
    
- Firewalld
    
- SSH hardening
    

### 🔥 Real Task

“Your server is exposed to internet. Lock it down.”

### 🧪 Exercises

```bash
firewall-cmd --add-service=http --permanent
firewall-cmd --reload

ss -tulnp
```

- Allow only SSH + HTTP
    
- Disable root login
    
- Use SSH keys
    

---

# 📦 PHASE 3 — STORAGE & FILESYSTEM

## Topics

- LVM (VERY IMPORTANT in real world)
    
- Mounting
    
- Disk expansion
    

### 🔥 Real Task

“Disk is full. Expand it without downtime.”

```bash
lvextend -L +5G /dev/mapper/root
resize2fs /dev/mapper/root
```

---

# 🧾 PHASE 4 — LOGGING & TROUBLESHOOTING

## Topics

- `/var/log`
    
- journald
    
- logrotate
    

### 🔥 Real Task

“Production app crashed at 2 AM. Find why.”

```bash
journalctl -xe
tail -f /var/log/messages
```

---

# 🌍 PHASE 5 — WEB SERVER (NGINX)

## Topics

- Reverse proxy
    
- Load balancing
    
- SSL
    

### 🔥 Real Task

“Deploy a website behind NGINX”

```nginx
location / {
    proxy_pass http://app_server;
}
```

---

# ⚙️ PHASE 6 — APPLICATION SERVER

Choose:

- Node.js OR
    
- Tomcat
    

### 🔥 Real Task

“Deploy backend app and connect with NGINX”

---

# 🗄️ PHASE 7 — DATABASE (MySQL)

## Topics

- Users & privileges
    
- Backup/restore
    
- Performance basics
    

### 🔥 Real Task

“Database is slow + backup required”

```bash
mysqldump -u root -p db > backup.sql
```

---

# 🐳 PHASE 8 — DOCKER (CORE DEVOPS)

## Topics

- Images
    
- Containers
    
- Volumes
    

### 🔥 Real Task

“Containerize your app”

```bash
docker build -t myapp .
docker run -d -p 80:3000 myapp
```

---

# 📦 PHASE 9 — DOCKER COMPOSE

## 🔥 Real Task

“Run full stack (web + app + db)”

```yaml
services:
  web:
  app:
  db:
```

---

# 🔁 PHASE 10 — CI/CD (JENKINS)

## Topics

- Pipelines
    
- SSH deploy
    

### 🔥 Real Task

“Auto deploy on git push”

---

# 📊 PHASE 11 — MONITORING

## Tools

- Prometheus
    
- Grafana
    
- ELK
    

### 🔥 Real Task

“Server CPU spikes — find cause”

---

# 🔐 PHASE 12 — SECURITY (REAL WORLD)

## Topics

- Fail2ban
    
- SELinux basics
    
- Hardening
    

---

# ☁️ PHASE 13 — ADVANCED (OPTIONAL)

- Kubernetes
    
- HAProxy
    
- Ansible
    

---

# 🧪 HOW EACH MODULE WILL WORK

For every topic, I’ll give you:

### 1. Explanation (simple but deep)

### 2. Real-world scenario

### 3. Commands breakdown

### 4. Hands-on lab

### 5. Challenge (no solution first)

---

# 📘 SAMPLE (DETAILED STYLE)

## Topic: File Permissions

### 🔍 Concept

Linux uses:

- Read (r)
    
- Write (w)
    
- Execute (x)
    

### 🧪 Real Scenario

“You have a dev team. Only they can modify code.”

### 💻 Practice

```bash
groupadd devteam
usermod -aG devteam user1

chown -R :devteam /app
chmod -R 770 /app
```

### 🎯 Challenge

- Create `/secure`
    
- Only one user can access
    
- Others denied
    

---

# 🚀 HOW WE CONTINUE

If you want, I’ll build this like a **full guided course**, step-by-step with depth like a real book.

👉 Next step I recommend:  
I start with:

## **PHASE 0 + PHASE 1 (DETAILED — like 50+ pages equivalent)**

- Full explanations
    
- Labs
    
- Mistakes to avoid
    
- Real-world debugging
    

---

# ⚠️ IMPORTANT (REAL TALK)

- This will take **weeks to months**
    
- You must **practice everything**
    
- Don’t just read — break your lab and fix it
    

---

If you’re serious, say:

👉 **“Start Phase 0 (full deep mode)”**

And I’ll begin building your _real system admin + DevOps mastery path_ step by step.
