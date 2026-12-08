# Phase 1

---

## 🧠 Step 1: Define Roles for Each VM

You already named them well, so stick to this:

- **lab-web-01 → Web / Reverse Proxy (NGINX)**
    
- **lab-app-01 → Application Server (Tomcat / Node / WildFly)**
    
- **lab-mon-01 → Monitoring (ELK / Prometheus / Grafana)**
    
- **lab-devops-01 → CI/CD + Automation (Jenkins, Ansible)**
    

---

## ⚙️ Step 2: Set Up SSH Key-Based Access (VERY IMPORTANT)

From `lab-devops-01`, configure passwordless SSH to all nodes:

```bash
ssh-keygen -t rsa
ssh-copy-id root@lab-web-01
ssh-copy-id root@lab-app-01
ssh-copy-id root@lab-mon-01
```

👉 This is required for:

- Ansible
    
- Jenkins deployments
    
- Automation
    

---

## 📦 Step 3: Install Core Components

### 🔹 On lab-web-01 (NGINX)

```bash
dnf install nginx -y
systemctl enable --now nginx
```

Later you’ll configure it as:

- Reverse proxy → `lab-app-01`
    
- Load balancer (future)
    

---

### 🔹 On lab-app-01 (Application Server)

Pick ONE stack (don’t mix initially):

Option A (recommended for you since you used it before):

- WildFly
    

Option B:

- Tomcat
    

Option C:

- Node.js (PM2)
    

Example (Tomcat):

```bash
dnf install tomcat -y
systemctl enable --now tomcat
```

---

### 🔹 On lab-mon-01 (Monitoring)

Start simple:

- Node Exporter (for metrics)
    
- Later: Prometheus + Grafana OR ELK (you already tried ELK before)
    

---

### 🔹 On lab-devops-01 (Automation)

Install:

```bash
dnf install ansible git -y
```

Then install Jenkins manually (you’ve used it before)

---

## 🔗 Step 4: Connect Web → App

On `lab-web-01`, configure NGINX reverse proxy:

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://lab-app-01:8080;
    }
}
```

Restart:

```bash
systemctl restart nginx
```

👉 Now test:

```
http://lab-web-01
```

---

## 🔄 Step 5: Create First Automation (Ansible)

On `lab-devops-01`:

Create inventory:

```ini
[web]
lab-web-01

[app]
lab-app-01

[mon]
lab-mon-01
```

Test:

```bash
ansible all -m ping
```

---

## 🚀 Step 6: CI/CD Flow (Next Big Step)

After above works:

1. Install Jenkins on `lab-devops-01`
    
2. Create pipeline:
    
    - Pull code from Git
        
    - Deploy to `lab-app-01`
        
    - Reload service
        
3. Later:
    
    - Integrate with NGINX
        
    - Add zero-downtime deployment
        

---

## 📊 Step 7: Monitoring (after system works)

- Install Node Exporter on all VMs
    
- Setup Prometheus on `lab-mon-01`
    
- Add Grafana dashboards
    

---

## 🧩 What You Are Building (Important)

You’re basically creating this:

```
User → NGINX (web) → App Server → Logs/Metrics → Monitoring
                        ↑
                    Jenkins + Ansible
```

---

## ⚠️ Don’t Make This Mistake

Don’t jump into:

- Kubernetes ❌
    
- Docker Swarm ❌
    

👉 First master:

- VM-based architecture
    
- Networking
    
- Reverse proxy
    
- CI/CD
    
- Monitoring
    

---

## ✔️ Your Immediate Next Task (Do This Now)

1. Setup SSH key from devops → all nodes
    
2. Install NGINX on web
    
3. Install Tomcat/WildFly on app
    
4. Configure reverse proxy
    
5. Test end-to-end
    

---

If you want, I can guide you step-by-step like a lab:

👉 “Do this → check this → expected output → next step”

Just say: **guide me stepwise** and I’ll walk you like a real production setup.
