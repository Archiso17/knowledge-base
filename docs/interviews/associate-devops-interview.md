# Associate DevOps Engineer — Interview Guide

**Candidate:** ________________ **Date:** ________ **Interviewer(s):** ________________
**Interview type:** ☐ Phone screen ☐ Technical round ☐ Final round

---

## 📋 How to Use This Guide

1. Ask questions in order within each section; skip around between sections as needed.
2. Score each answer **immediately** using the rubric below.
3. Hands-on labs are optional per round — pick **at least one** for technical rounds.
4. Fill in the **Score Summary** table at the bottom before deciding.

### Scoring Rubric

| Score | Meaning |
|-------|---------|
| **0** | No answer / completely off track |
| **1** | Partially correct, missing key concepts |
| **2** | Correct but shallow — no real-world examples |
| **3** | Deep, correct, backed by experience/examples |

> ⏱️ Suggested time: **2–3 min** per theory question, **10–20 min** per hands-on lab.

---

## 1️⃣ Networking (Fundamentals Every Sysadmin Must Know)

| # | Question | Difficulty | Score (0–3) | Notes |
|---|----------|-----------|-------------|-------|
| N1 | Walk me through what happens when you type `google.com` in a browser and press Enter. Cover DNS → TCP → TLS as far as you can go. | ⭐ Easy | | *Look for: DNS cache → resolver → root/TLD/authoritative → TCP 3-way handshake → TLS handshake → HTTP request* |
| N2 | What is the difference between a **public IP** and a **private IP**? Which RFC defines private ranges? | ⭐ Easy | | *RFC 1918: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`* |
| N3 | Explain subnetting: how many hosts fit in a `/26`? Why would you subnet a network? | ⭐⭐ Medium | |/26 = 62 usable hosts (64 − 2). Look for: broadcast domains, IP conservation, segmentation* |
| N4 | What's the difference between **TCP** and **UDP**? Give a real example where you'd choose UDP. | ⭐ Easy | |*DNS, VoIP, streaming — speed over reliability* |
| N5 | A user says "the internet is down." What are your first 5 diagnostic commands/steps? | ⭐⭐ Medium | | *Look for layered approach: link layer (`ip link`) → gateway ping → public IP ping → DNS check (`nslookup`) → port test (`Test-NetConnection`)* |
| N6 | Explain what a **reverse proxy** does and why you'd put one in front of an app server. | ⭐⭐ Medium | | *Nginx/Traefik/Azure Front Door — TLS termination, load balancing, caching, hiding backend* |
| N7 | Ports trivia (rapid fire): SSH, HTTPS, DNS, RDP, SMTP, SQL Server default ports? | ⭐ Easy | | *22, 443, 53, 3389, 25, 1433* |
| N8 | What is a **firewall security group vs. ACL vs. host firewall**? Where does each sit? | ⭐⭐ Medium | | |

---

## 2️⃣ Windows Server Administration

| # | Question | Difficulty | Score (0–3) | Notes |
|---|----------|-----------|-------------|-------|
| W1 | A Windows Service keeps crashing every few minutes. How do you investigate? | ⭐⭐ Medium | | *Event Viewer (System/App logs), service recovery options, dependency check, `Get-EventLog`/`Get-WinEvent`* |
| W2 | What is **Active Directory**, and what problems does it solve in an enterprise? | ⭐ Easy | | |
| W3 | Explain **Group Policy** — give an example of something you've enforced with GPO (or would enforce). | ⭐⭐ Medium | | *Password policy, drive mapping, audit logging, firewall rules* |
| W4 | You need to open port 443 inbound on a Windows Server. Name two ways to do it — one GUI, one command line. | ⭐⭐ Medium | | *Windows Defender Firewall GUI / `New-NetFirewallRule -DisplayName 'HTTPS' -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow`* |
| W5 | How do you check disk space and identify what's consuming it on Windows Server via PowerShell? | ⭐⭐ Medium | | `Get-PSDrive`, `Get-ChildItem \| Sort Length -Desc`, WinDirStat/tree-size concept* |
| W6 | What's the difference between a **reboot pending update**, a **stuck service**, and a **hung process**? How do you tell them apart? | ⭐⭐⭐ Hard | | |
| W7 | Explain **NTFS permissions vs. Share permissions** — which takes precedence when accessing over SMB? | ⭐⭐⭐ Hard | | *Most restrictive wins across the two* |
| W8 | How would you remotely manage a fleet of Windows Servers without logging into each one? | ⭐⭐ Medium | | *PowerShell Remoting/WinRM, Ansible, GPO, Azure Arc* |

---

## 3️⃣ Linux Server Administration

| # | Question | Difficulty | Score (0–3) | Notes |
|---|----------|-----------|-------------|-------|
| L1 | Where are Linux logs stored, and what's the difference between `journalctl` and `/var/log/syslog`? | ⭐ Easy | | |
| L2 | A process is eating 100% CPU. Walk me through identifying and killing it. | ⭐ Easy | | *top/htop → PID → kill/graceful SIGTERM → SIGKILL if stuck* |
| L3 | What is the difference between **systemd services** started via `systemctl start` vs. enabling them? | ⭐ Easy | | *start = now only; enable = at boot (symlink creation)* |
| L4 | Explain file permissions: what does `-rwxr-x---` mean, and who is it for? | ⭐ Easy | | *Owner rwx, group r-x, others none; chmod/chown* |
| L5 | How do you find all files larger than 100 MB under `/var` and safely free space on a full disk? | ⭐⭐ Medium | | *`du -sh /var/*`, `find /var -size +100M`, truncate log files rather than delete while app holds FDs* |
| L6 | What happens when an SSH session drops mid-deployment? How do you keep long jobs running? | ⭐⭐ Medium | | *nohup, tmux/screen, systemd-run* |
| L7 | Explain the boot process of a modern Linux server up to login prompt. | ⭐⭐⭐ Hard | | *BIOS/UEFI → bootloader (GRUB) → kernel + initramfs → systemd targets → services → getty/SSH* |
| L8 | What is **swap**, and what does high swap usage actually tell you about a system? | ⭐⭐ Medium | | *Memory pressure; look for swappiness, OOM killer awareness* |
| L9 | How do you make a change to a running nginx config take effect **without dropping active connections**? | ⭐⭐ Medium | | `nginx -t` then `systemctl reload nginx` (graceful) vs restart* |
| L10 | You suspect someone brute-forcing SSH. What evidence do you collect and what mitigations do you apply? | ⭐⭐⭐ Hard | | */var/log/auth.log or journalctl, fail2ban, key-only auth, disable root login, non-standard port (weak), firewall allowlisting* |

---

## 4️⃣ DevOps Core (CI/CD, Containers, Cloud, IaC)

| # | Question | Difficulty | Score (0–3) | Notes |
|---|----------|-----------|-------------|-------|
| D1 | In your own words: what problem does **DevOps** solve that traditional siloed ops didn't? | ⭐ Easy | | |
| D2 | Describe a **CI/CD pipeline** you'd build for a simple web app. Stages? Gates? | ⭐⭐ Medium | | *Build → unit tests → lint/security scan → artifact → deploy to staging → smoke tests → promote to prod* |
| D3 | What is **Infrastructure as Code**, and how is it different from configuration management? Name one tool for each. | ⭐⭐ Medium | | *Terraform/Pulumi vs Ansible/Chef — provisioning vs drift/config* |
| D4 | Docker: what's the difference between an **image** and a **container**? What makes an image layer useful? | ⭐ Easy | | *Layer caching, small images* |
| D5 | Your Docker build takes 15 minutes and teammates complain. How do you speed it up? | ⭐⭐ Medium | | *Layer ordering (deps before source), multi-stage builds, .dockerignore, base image slimming, BuildKit cache mounts* |
| D6 | What is the difference between **horizontal and vertical scaling**? When would you pick each? | ⭐ Easy | | |
| D7 | Explain **blue/green vs. rolling deployment vs. canary**. Which would you use for a risky schema migration? | ⭐⭐⭐ Hard | | *Canary/blue-green with rollback plan; migrations must be backward compatible* |
| D8 | A production deploy just broke the site. The pipeline has already finished. What are your first 3 actions? | ⭐⭐ Medium | | *Roll back first (restore service) before root-causing; communicate status; then investigate* |
| D9 | What is a **secret** in CI/CD context, and where should secrets NEVER live? | ⭐ Easy | | *Never in code/logs/pipeline YAML plaintext; vaults, secret managers, masked variables* |
| D10 | What does **monitoring vs. observability** mean? Name metrics you'd alert on for a web server. | ⭐⭐ Medium | | *CPU/mem/disk/latency p95/error rate/saturation — USE method; alerts on symptoms users feel* |
| D11 | Git: teammate force-pushed to main and clobbered changes. How do you recover, and how do you prevent it? | ⭐⭐⭐ Hard | | *reflog, protected branches, branch policies* |
| D12 | What is **idempotency**, and why does it matter for automation scripts and Ansible playbooks? | ⭐⭐⭐ Hard | | *Run twice = same state as once* |

---

## 5️⃣ Behavioral / Ops Mindset (Quick Fire)

| # | Question | Score (0–3) | Notes |
|---|----------|-------------|-------|
| B1 | It's Friday 6 PM and a non-critical server shows a failing RAID disk. Fix now, or wait until Monday? Justify. | | *Risk assessment, redundancy, change windows — no single right answer; evaluate reasoning* |
| B2 | Tell me about a production incident you caused or fixed. What changed afterwards? | | |
| B3 | You don't know the answer to a problem. What's your process? | | *Docs, logs, isolate variables, ask with context — penalize guessing-in-prod* |
| B4 | How do you document what you do so the next person isn't lost? | | |

---

## 🔬 Section 6: Hands-On Labs (Real-World Simulation)

> Pick **one or two** labs depending on time. Provide a sandbox VM/container. Let the candidate talk through their thinking out loud. **Searching docs/Google is allowed** — we're testing methodology, not memory.

---

### 🧪 Lab A — "The Website Is Down" (Linux · 20 min) ⭐ Recommended

**Setup for interviewer (before interview):**
```bash
# On the lab VM — break nginx in three subtle ways:
sudo systemctl stop nginx
sudo bash -c 'echo "listen 80;" >> /etc/nginx/sites-enabled/default'      # duplicate listen
sudo sed -i 's/index index.html/index.html/' /etc/nginx/sites-enabled/default  # missing index directive
sudo rm /etc/nginx/ssl/server.crt 2>/dev/null                              # if tls configured, remove cert
```

**Scenario given to candidate:**
> "Users report our internal site at `http://lab-server` returns connection refused / errors. You have sudo access on the box. Find the problem(s) and restore service. Talk out loud as you work."

**What good looks like:**
- [ ] Checks service status first: `systemctl status nginx`
- [ ] Reads the actual error output instead of guessing
- [ ] Runs `nginx -t` to validate config before restarting
- [ ] Finds **all three issues**, not just the first
- [ ] Restarts/reloads and verifies with `curl http://localhost`
- [ ] Mentions checking logs: `/var/log/nginx/error.log`, `journalctl -u nginx`

**Red flags:** Reboots the machine immediately; edits config randomly without reading errors; declares victory without verifying.

---

### 🧪 Lab B — "Disk Full at 3 AM" (Linux · 15 min)

**Setup for interviewer:**
```bash
sudo fallocate -l 8G /var/log/app/huge.log     # fill a fake log
# Ensure / has limited free space visible in df
```

**Scenario:**
> "`df -h` shows `/` at 98%. Alerts are firing. The app is still running. Free up space **without breaking the running application**."

**What good looks like:**
- [ ] Uses `du -xh --max-depth=1 /` (or ncdu) to locate the offender — doesn't delete blindly
- [ ] Knows deleting an open log file doesn't free space until the FD closes
- [ ] Truncates safely: `truncate -s 0 /var/log/app/huge.log` (or `: > file`)
- [ ] Proposes prevention: **logrotate** policy, disk alerts before 98%

---

### 🧪 Lab C — "Can You Reach It?" (Networking · 15 min)

**Setup:** Break DNS or block a port on the lab VM (e.g., point resolv.conf at a dead resolver, or `iptables -A OUTPUT -p tcp --dport 443 -j REJECT`).

**Scenario:**
> "From this VM, `curl https://api.example.com` hangs forever. Ping to `8.8.8.8` works. Diagnose."

**What good looks like:**
- [ ] Recognizes the split: **ICMP works ≠ TCP/DNS works**
- [ ] Tests layers separately: `nslookup api.example.com` (DNS), `curl -v` (where does it hang?), `nc -zv host 443` / `Test-NetConnection` (port reachability)
- [ ] Checks local firewall/proxy env vars (`HTTP_PROXY`)
- [ ] States a clear hypothesis before each fix attempt

---

### 🧪 Lab D — "Stuck Service" (Windows Server · 20 min)

**Setup:** On a Windows lab VM, install any dummy service (or use a built-in like `Spooler`) then set its executable path to a broken binary or revoke its logon permissions.

**Scenario:**
> "This Windows service refuses to start. Users depend on it. Fix it."

**What good looks like:**
- [ ] Opens Event Viewer / runs `Get-WinEvent -LogName System -MaxEvents 50`
- [ ] Checks service account & dependencies: `Get-Service`, `sc.exe qc <name>`
- [ ] Attempts start and reads the actual error code (not just "it failed")
- [ ] Fixes cause, sets recovery options (`Restart on Failure`)
- [ ] Verifies the dependent functionality, not just green status

---

### 🧪 Lab E — "Pipeline Is Red" (CI/CD · 20 min)

**Setup:** Provide access to a sample repo with a GitHub Actions/GitLab/Azure DevOps pipeline that fails at the test stage due to (a) a flaky test and (b) a hardcoded path that differs on agents.

**Scenario:**
> "The main branch pipeline has been failing since yesterday. Teammates are blocked. Get it green — properly, not by deleting tests."

**What good looks like:**
- [ ] Reads the raw job logs first, top error down
- [ ] Reproduces locally before pushing "fix" commits
- [ ] Identifies both root causes (flaky test + hardcoded path)
- [ ] Fixes the path portability issue (env var / relative path)
- [ ] Discusses retry policies for genuinely flaky external deps vs masking real bugs

---

## 📊 Score Summary

| Section | Max Possible | Actual | Comments |
|---------|-------------|--------|----------|
| 1. Networking | 24 | | |
| 2. Windows Server | 24 | | |
| 3. Linux Server | 30 | | |
| 4. DevOps Core | 36 | | |
| 5. Behavioral | 12 | | |
| 6. Hands-on Labs *(per lab, judge holistically)* | ☐ Strong ☐ OK ☐ Weak | | |

**Hands-on verdict:** ☐ Debugged systematically ☐ Got lucky ☐ Flailed

### Overall Recommendation

☐ **Strong Hire** — solid fundamentals + systematic troubleshooting
☐ **Hire** — some gaps, trainable
☐ **No Hire** — weak fundamentals or poor troubleshooting instincts
☐ **Strong No Hire**

**Final notes:**
```
_________________________________________________________________
_________________________________________________________________
_________________________________________________________________
```

---

*💡 Interviewer tip: The best predictor for associate-level success is **how they debug**, not what they memorize. Watch for: forming hypotheses, isolating variables, reading actual error messages, and verifying fixes.*
