
# 100 Days to Linux SysAdmin — RHEL 10

**Platform:** Red Hat Enterprise Linux 10 (VM) **Goal:** Production-ready Linux SysAdmin for critical business environments **Method:** One focused session per day (1–2 hours). Complete the real-world challenge before moving on.

---

## Phase 1 — Linux Foundations & RHEL Internals (Days 1–20)

---

### Day 1 — The Linux Filesystem: Understand the Tree

**Tag:** Filesystem

**What:** RHEL uses the FHS (Filesystem Hierarchy Standard). Before you touch anything, you must understand what lives where and why.

**Tasks:**

- Navigate `/`, `/etc`, `/var`, `/home`, `/proc`, `/sys`, `/dev`, `/tmp` and understand each directory's purpose
- Use `ls -la`, `tree`, and `stat` to inspect directories
- Understand absolute vs relative paths

**Real-world challenge:** Find all config files modified in the last 24 hours under `/etc` using `find`.

```bash
find /etc -type f -mtime -1 -ls
```

---

### Day 2 — Users, Groups & Permissions Deep Dive

**Tag:** Users

**What:** In any company, user and group management is daily work. RHEL uses shadow passwords and PAM.

**Tasks:**

- Create users with `useradd`, set passwords, lock/unlock accounts
- Create groups and add users with `usermod -aG`
- Understand octal permissions and `chmod`, `chown`, `chgrp`
- Read `/etc/passwd`, `/etc/shadow`, `/etc/group`

**Real-world challenge:** Create a group called `devops`, create 3 users, add them to the group, create `/data/devops` owned by that group where all members can read/write but others cannot.

```bash
chmod 770 /data/devops && chown :devops /data/devops
```

---

### Day 3 — Text Processing Powertools

**Tag:** CLI

**What:** SysAdmins live in the terminal. `grep`, `awk`, `sed`, `cut`, `sort`, `uniq` are your daily tools for log parsing and config editing.

**Tasks:**

- Use `grep -E` with regex to find patterns in `/var/log/messages`
- Use `awk` to extract fields from `/etc/passwd`
- Use `sed` to find and replace strings in config files
- Pipeline: `cat file | grep | sort | uniq -c | sort -rn`

**Real-world challenge:** Parse `/var/log/secure` and extract the top 5 IPs that have failed SSH login attempts, sorted by count.

```bash
grep 'Failed password' /var/log/secure | awk '{print $11}' | sort | uniq -c | sort -rn | head -5
```

---

### Day 4 — The Boot Process: From BIOS to Login

**Tag:** Internals

**What:** When a production server won't boot, you need to know every stage. RHEL uses GRUB2 and systemd.

**Tasks:**

- Trace: BIOS/UEFI → GRUB2 → kernel → initramfs → systemd → login
- Use `systemd-analyze blame` to see boot time bottlenecks
- Explore `/boot` — vmlinuz, initramfs, grub.cfg
- Interrupt GRUB to enter single-user/rescue mode (practice this)

**Real-world challenge:** Intentionally set a wrong kernel parameter in GRUB, boot, observe the failure, fix it from rescue mode.

```bash
systemd-analyze blame | head -20
```

---

### Day 5 — systemd: Service Management

**Tag:** systemd

**What:** Every service in RHEL is managed by systemd. This is non-negotiable for any SysAdmin.

**Tasks:**

- Start, stop, restart, enable, disable, mask services with `systemctl`
- Use `systemctl status` to read service health and recent logs
- List all running services: `systemctl list-units --type=service`
- Read a `.service` unit file in `/usr/lib/systemd/system/`

**Real-world challenge:** Create a custom systemd service that runs a shell script on boot and logs `server started` with a timestamp to `/var/log/myapp.log`.

```bash
systemctl enable --now myapp.service
```

---

### Day 6 — Processes & Resource Inspection

**Tag:** Processes

**What:** Production servers hit CPU/memory limits. You need to find what's consuming resources in seconds.

**Tasks:**

- Use `ps aux`, `top`, `htop` to inspect processes
- Kill processes with `kill`, `killall`, `pkill` (SIGTERM vs SIGKILL)
- Use `lsof` to see open files and network connections per process
- Use `pmap` and `/proc/PID` to inspect a process's memory

**Real-world challenge:** Find the top 3 CPU-consuming processes, get their PID, list all files they have open, then write a one-liner that kills any process using more than 80% CPU.

```bash
ps aux --sort=-%cpu | awk 'NR>1 && $3>80 {print $2}' | xargs kill
```

---

### Day 7 — Storage Basics: Disks, Partitions, Filesystems

**Tag:** Storage

**What:** Every server needs storage. Understanding block devices, partitions, and filesystems is foundational.

**Tasks:**

- List block devices with `lsblk`, `fdisk -l`, `blkid`
- Partition a disk with `fdisk` and `parted`
- Create XFS and ext4 filesystems with `mkfs`
- Mount filesystems manually and persistently via `/etc/fstab`
- Use `df -h` and `du -sh` to check disk usage

**Real-world challenge:** Add a new virtual disk to your VM, partition it, create an XFS filesystem, mount it at `/mnt/data`, and make it persist across reboots.

```bash
echo 'UUID=$(blkid -s UUID -o value /dev/sdb1)  /mnt/data  xfs  defaults  0  2' >> /etc/fstab
```

---

### Day 8 — LVM: Logical Volume Manager

**Tag:** Storage

**What:** RHEL uses LVM by default. In production, you'll resize volumes, add disks, and extend space without downtime.

**Tasks:**

- Understand PV → VG → LV hierarchy
- Create a PV, VG, and LV from scratch
- Format and mount an LV
- Extend an LV while it's mounted (`lvextend` + `xfs_growfs`)

**Real-world challenge:** Simulate running out of disk space on `/dev/rhel/root`. Add a new physical disk, extend the VG, extend the LV, grow the filesystem — without rebooting.

```bash
lvextend -L +5G /dev/rhel/root && xfs_growfs /
```

---

### Day 9 — Package Management with dnf

**Tag:** Packages

**What:** `dnf` is the RHEL package manager. You'll use it daily to install, update, and manage software.

**Tasks:**

- Install, remove, update packages with `dnf`
- List installed packages and search for packages
- Manage repos in `/etc/yum.repos.d/`
- Use `dnf history` to undo installs
- Enable/disable repos with `dnf config-manager`

**Real-world challenge:** Add the EPEL repository, install `htop` and `tmux`, then use `dnf history` to roll back the installation. Verify they're gone.

```bash
dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```

---

### Day 10 — Vim for SysAdmins

**Tag:** Tools

**What:** You're already using Vim. Now learn the moves that matter for editing config files quickly.

**Tasks:**

- Master: `gg`, `G`, `/`, `n`, `N`, `dd`, `yy`, `p`, `u`, `Ctrl-r`, `:wq!`, `:set number`
- Use `:/pattern` and `:%s/old/new/g` for find/replace in configs
- Open multiple files: `vim -O file1 file2`
- Use Vim to edit `/etc/hosts`, `/etc/fstab` without errors

**Real-world challenge:** Open `/etc/ssh/sshd_config`, find the line with `PasswordAuthentication`, change it to `no`, write and exit — all under 20 seconds.

```bash
vim +/PasswordAuthentication /etc/ssh/sshd_config
```

---

### Day 11 — Shell Scripting I: Variables, Conditions, Loops

**Tag:** Scripting

**What:** Scripting turns repetitive tasks into automated ones. This is the skill that separates good SysAdmins.

**Tasks:**

- Variables, quoting rules (`$VAR` vs `"$VAR"` vs `'$VAR'`)
- `if/elif/else` with file tests (`-f`, `-d`, `-z`, `-n`)
- `for` loops over files, arrays, command output
- `while` loops with `read` for processing files line by line

**Real-world challenge:** Write a script that checks if a list of services (`sshd`, `chronyd`, `firewalld`) are running. If any is stopped, start it and log the event with a timestamp to `/var/log/service-watchdog.log`.

```bash
systemctl is-active --quiet $svc || (systemctl start $svc && echo "$(date): started $svc" >> /var/log/service-watchdog.log)
```

---

### Day 12 — Shell Scripting II: Functions, Arguments, Error Handling

**Tag:** Scripting

**What:** Production scripts must handle failures gracefully. `set -euo pipefail` is your friend.

**Tasks:**

- Functions with local variables and return values
- `$1 $2 $@ $#` for argument handling
- `set -euo pipefail` to catch errors
- `trap` for cleanup on exit or error
- Exit codes and how to check them (`$?`)

**Real-world challenge:** Write a user-provisioning script that takes a username as argument, creates the user, sets a random password, creates a home directory, adds to a group, and logs a summary. Fails safely if user already exists.

```bash
id $1 &>/dev/null && { echo 'User exists'; exit 1; }
```

---

### Day 13 — cron & Scheduled Tasks

**Tag:** Automation

**What:** Scheduled jobs run backups, cleanups, and reports. Understanding cron is essential in any production environment.

**Tasks:**

- Write crontab entries (`minute hour dom month dow`)
- Use `crontab -e`, `crontab -l`, `/etc/cron.d/`
- Difference between `cron.daily/hourly/weekly` and crontab
- Use `anacron` for machines that aren't always on
- Log cron output properly

**Real-world challenge:** Schedule a job that runs every day at 2am, checks disk usage, and if any filesystem is over 85%, writes an alert to `/var/log/disk-alert.log`.

```bash
0 2 * * * /usr/local/bin/disk-check.sh >> /var/log/disk-alert.log 2>&1
```

---

### Day 14 — journald & Log Management

**Tag:** Logging

**What:** Logs are your eyes into what's happening on a server. RHEL uses `systemd-journald` + `rsyslog`.

**Tasks:**

- Use `journalctl -u service`, `-f`, `--since`, `--until`, `-p err`
- Understand `/var/log/messages`, `secure`, `maillog`, `cron`
- Configure rsyslog to forward logs to a central server
- Set journal size limits in `/etc/systemd/journald.conf`
- Use `logger` to write custom entries to syslog

**Real-world challenge:** Set up log rotation for a custom app log at `/var/log/myapp.log` — rotate weekly, keep 4 weeks, compress old logs. Test it with `logrotate -d`.

```bash
logrotate -d /etc/logrotate.d/myapp
```

---

### Day 15 — SSH Hardening & Key-Based Auth

**Tag:** Security

**What:** SSH is the entry point to every server. Hardening it is the first security task in any new deployment.

**Tasks:**

- Generate SSH key pair (Ed25519) and configure `authorized_keys`
- Disable password authentication in `sshd_config`
- Change default port, disable root login, set `AllowUsers`
- Use `ssh-copy-id` and understand `.ssh` permissions (700/600)
- Configure SSH client config `~/.ssh/config` for jump hosts

**Real-world challenge:** Harden your RHEL SSH: key-only auth, no root login, custom port 2222, max 3 auth tries. Test that password login is rejected. Test key login works.

```bash
ssh -p 2222 -i ~/.ssh/id_ed25519 user@server
```

---

### Day 16 — sudo & Privilege Escalation

**Tag:** Security

**What:** In production, nobody logs in as root. `sudo` controls who can do what with a full audit trail.

**Tasks:**

- Edit `/etc/sudoers` safely with `visudo`
- Grant specific commands to users without full sudo
- Create `/etc/sudoers.d/` drop-in files for teams
- Use `NOPASSWD` carefully — understand the risks
- Review sudo logs in `/var/log/secure`

**Real-world challenge:** Create a `webadmin` user who can restart nginx and httpd only, with no password prompt, but cannot do anything else as root. Verify the restriction.

```bash
%webadmin ALL=(ALL) NOPASSWD: <your-password> restart nginx, /usr/bin/systemctl restart httpd
```

---

### Day 17 — Networking Basics on RHEL

**Tag:** Networking

**What:** Network configuration is core SysAdmin work. RHEL uses NetworkManager and `nmcli`.

**Tasks:**

- Use `nmcli` to configure static IP, gateway, DNS
- Understand `/etc/hosts`, `/etc/resolv.conf`, `/etc/nsswitch.conf`
- Use `ip addr`, `ip route`, `ss -tlnp`, `ping`, `traceroute`
- Configure a second NIC with a different subnet

**Real-world challenge:** Configure your RHEL VM with a static IP (no DHCP), set a custom DNS server (1.1.1.1), and verify DNS resolution with `dig` and `nslookup`.

```bash
nmcli con mod 'ens33' ipv4.method manual ipv4.addresses 192.168.1.100/24 ipv4.dns 1.1.1.1
```

---

### Day 18 — SELinux: Mandatory Access Control

**Tag:** Security

**What:** SELinux is on by default on RHEL and is the #1 cause of confusion for new admins. Never disable it.

**Tasks:**

- Understand enforcing vs permissive vs disabled modes
- Use `getenforce`, `setenforce`, `sestatus`
- Read AVC denials in `/var/log/audit/audit.log`
- Use `ausearch` and `audit2why` to diagnose denials
- Use `setsebool` to toggle SELinux booleans

**Real-world challenge:** Deploy a web file at a non-standard path. Watch it fail due to SELinux. Use `ausearch` + `audit2allow` to fix it by adding the correct file context with `semanage fcontext`.

```bash
semanage fcontext -a -t httpd_sys_content_t '/webdata(/.*)?'
```

---

### Day 19 — firewalld: Host-Based Firewall

**Tag:** Security

**What:** `firewalld` controls incoming/outgoing traffic. Every production server must have a firewall policy.

**Tasks:**

- Understand zones (public, internal, dmz, trusted)
- Allow/deny services and ports with `firewall-cmd`
- Make rules permanent with `--permanent` and reload
- Understand rich rules for complex scenarios
- Use `--list-all` to audit current rules

**Real-world challenge:** Simulate a web server: allow HTTP and HTTPS from anywhere. Allow SSH only from the 192.168.1.0/24 subnet. Block everything else. Verify with `nmap` from another machine.

```bash
firewall-cmd --add-rich-rule='rule family=ipv4 source address=192.168.1.0/24 service name=ssh accept' --permanent
```

---

### Day 20 — Week 3 Project: New Server Build

**Tag:** Project

**What:** Real world: you just got a new RHEL server. Build it from scratch as if it's going into production.

**Tasks:**

- Set hostname, timezone, NTP sync with `chronyc`
- Create admin user, disable root SSH, configure sudo
- Set static IP, configure firewalld
- Install baseline packages, enable automatic security updates with `dnf-automatic`
- Write a post-install checklist script that verifies all settings

**Real-world challenge:** Deliver a complete server baseline script that a junior admin can run on any new RHEL machine to apply your company's hardening standard. It must be idempotent (safe to run twice).

```bash
bash server-baseline.sh && echo 'Baseline complete'
```

---

## Phase 2 — Core System Administration (Days 21–45)

---

### Day 21 — Advanced User Management & PAM

**Tag:** Users

**What:** Enterprise Linux uses PAM (Pluggable Authentication Modules) to control authentication policies.

**Tasks:**

- Set password complexity with `/etc/security/pwquality.conf`
- Set account lockout after failed attempts via `/etc/pam.d/system-auth`
- Configure password expiry with `chage`
- Understand `/etc/security/limits.conf` for resource limits per user

**Real-world challenge:** Configure the system so that after 3 failed logins, an account is locked for 15 minutes. Test it. Then unlock a locked account manually.

```bash
faillock --user testuser --reset
```

---

### Day 22 — Disk Quotas

**Tag:** Storage

**What:** In multi-user environments, disk quotas prevent any user from filling up shared storage.

**Tasks:**

- Enable quotas on a filesystem (`usrquota`, `grpquota` in fstab)
- Use `quotacheck`, `quotaon` to initialize
- Set soft and hard limits with `edquota`
- Monitor quota usage with `repquota -a`

**Real-world challenge:** Set a 500MB soft limit and 600MB hard limit for user `devuser` on `/home`. Test by creating files that exceed the soft limit — observe the warning. Exceed the hard limit and confirm the write is rejected.

```bash
edquota -u devuser
```

---

### Day 23 — NFS: Shared Storage Over the Network

**Tag:** Storage

**What:** NFS is used in nearly every enterprise Linux environment for shared home directories, application data, and backups.

**Tasks:**

- Configure an NFS server: `/etc/exports`, `exportfs -r`
- Mount NFS shares on clients manually and via `/etc/fstab`
- Use `showmount -e` to see exports
- Understand NFS versions (v3 vs v4) and security implications
- Adjust firewalld for NFS ports

**Real-world challenge:** Set up NFS between two VMs. Export `/data/shared` on the server. Mount it on the client. Verify both users can read/write. Then test what happens when the NFS server goes down while a file is open on the client.

```bash
mount -t nfs 192.168.1.10:/data/shared /mnt/shared
```

---

### Day 24 — Autofs: Automounting on Demand

**Tag:** Storage

**What:** In large environments with many users, mounting all NFS shares at boot is impractical. Autofs mounts on demand.

**Tasks:**

- Install and configure autofs
- Create `/etc/auto.master` and `/etc/auto.data`
- Test: `ls /mnt/auto/share` triggers mount
- Understand idle timeout and unmounting

**Real-world challenge:** Configure autofs to auto-mount user home directories from an NFS server. Each user's home should appear at `/home/nfs/<username>` when they log in.

```bash
automount -f -v
```

---

### Day 25 — RAID Concepts & Practice with mdadm

**Tag:** Storage

**What:** RAID provides redundancy. A good SysAdmin knows how to set it up and recover from a failed disk.

**Tasks:**

- Understand RAID 0, 1, 5, 6, 10 — when to use each
- Create a RAID 1 array with `mdadm` using two virtual disks
- Monitor RAID health with `mdadm --detail`
- Simulate a disk failure — remove a disk and watch degraded state
- Add a hot spare and watch it rebuild

**Real-world challenge:** Create RAID 5 with 3 disks. Pull one disk. Observe degraded mode. Add a new disk to replace the failed one. Monitor the rebuild to completion.

```bash
mdadm --manage /dev/md0 --add /dev/sdd
```

---

### Day 26 — Backup Strategies: tar & rsync

**Tag:** Backup

**What:** Backups are your insurance policy. In any company, a SysAdmin owns the backup strategy.

**Tasks:**

- Full, incremental, differential backup concepts
- `tar -czf` for archives, `tar -tzf` to verify contents
- `rsync -avz --progress` for efficient sync
- `rsync --link-dest` for incremental backups with hardlinks
- Test restoring from your backup — a backup you haven't tested isn't a backup

**Real-world challenge:** Write a backup script using rsync that takes daily incremental backups of `/etc` and `/home` to `/backup/YYYY-MM-DD`, using hardlinks to avoid duplicating unchanged files.

```bash
rsync -avz --link-dest=/backup/yesterday /etc /backup/$(date +%Y-%m-%d)
```

---

### Day 27 — tmux: Terminal Multiplexer for Production Work

**Tag:** Tools

**What:** When working on production servers, losing your SSH connection mid-task is catastrophic. tmux sessions survive disconnects.

**Tasks:**

- Create sessions, windows, and panes
- Detach and reattach: `tmux new -s work`, `tmux attach -t work`
- Split panes: horizontal, vertical navigation
- Copy mode for scrolling and searching output
- Write `~/.tmux.conf` with useful defaults

**Real-world challenge:** SSH into your server, start a tmux session, begin a long-running command (a loop that runs for 60 seconds), detach, kill the SSH session, reconnect, reattach and verify the command is still running.

```bash
tmux attach -t work
```

---

### Day 28 — Process Management & Signals

**Tag:** Processes

**What:** Understanding signals and process states is critical when dealing with hung processes, runaway jobs, and graceful shutdowns.

**Tasks:**

- Signal types: SIGHUP(1) SIGINT(2) SIGTERM(15) SIGKILL(9) SIGUSR1/2
- Use `kill`, `pkill`, `killall` correctly
- Background jobs with `&`, `fg`, `bg`, `jobs`, `nohup`
- Process priority with `nice` and `renice`
- Zombie vs orphan processes

**Real-world challenge:** Start a process that ignores SIGTERM. Observe it ignores `kill -15`. Then terminate it with SIGKILL. Explain why SIGKILL cannot be trapped.

```bash
kill -9 $(pgrep -f myscript)
```

---

### Day 29 — Performance Monitoring & Tuning

**Tag:** Performance

**What:** When a server is slow, you need a methodical approach. USE Method: Utilization, Saturation, Errors.

**Tasks:**

- `vmstat`, `iostat`, `sar` for historical and real-time stats
- Identify CPU, memory, I/O bottlenecks
- Use `perf stat` for application profiling
- tuned profiles on RHEL: `throughput-performance`, `latency-performance`, `virtual-guest`
- `/proc/sys` tunable parameters and `sysctl`

**Real-world challenge:** Simulate disk I/O pressure with `dd`. Use `iostat -x 1` to observe disk utilization hitting 100%. Identify the PID causing it with `iotop`. Write a one-liner that kills the top I/O consumer.

```bash
iotop -boqq -n 3 | tail -1 | awk '{print $1}' | xargs kill
```

---

### Day 30 — Memory Management Deep Dive

**Tag:** Performance

**What:** Memory issues crash production services. Know how Linux manages memory, swapping, and the OOM killer.

**Tasks:**

- Understand `free -h` output: total, used, buff/cache, available
- `/proc/meminfo` — what all the fields mean
- Swappiness — what it does and when to tune it
- OOM Killer — how it works, how to read OOM logs
- Huge pages for database workloads

**Real-world challenge:** Configure swappiness to 10 persistently. Then simulate memory pressure. Observe OOM killer events in `/var/log/messages`. Understand which process was killed and why.

```bash
echo 'vm.swappiness=10' >> /etc/sysctl.d/99-tuning.conf && sysctl -p /etc/sysctl.d/99-tuning.conf
```

---

### Day 31 — Kernel Modules & Parameters

**Tag:** Internals

**What:** The Linux kernel is modular. Admins load, unload, and configure modules — and blacklist problematic ones.

**Tasks:**

- List loaded modules with `lsmod`
- Load/unload modules with `modprobe`
- View module info with `modinfo`
- Persist module loading via `/etc/modules-load.d/`
- Blacklist a module via `/etc/modprobe.d/`
- Set kernel parameters at boot via GRUB or `/etc/sysctl.d/`

**Real-world challenge:** Load the `br_netfilter` module, verify it's loaded, make it persistent on boot, and set `net.bridge.bridge-nf-call-iptables=1`. These are required for Kubernetes — simulate a pre-flight check script.

```bash
modprobe br_netfilter && sysctl net.bridge.bridge-nf-call-iptables=1
```

---

### Day 32 — Network Bonding & Teaming

**Tag:** Networking

**What:** Production servers need redundant network connections. Bonding or teaming two NICs provides failover and load balancing.

**Tasks:**

- Understand bonding modes: active-backup, 802.3ad (LACP), round-robin
- Configure `bond0` with `nmcli` using two NICs
- Test failover: take one NIC down with `ip link set eth0 down`
- View bond status in `/proc/net/bonding/bond0`

**Real-world challenge:** Configure a bonded interface in active-backup mode. Ping continuously from another machine. Pull one NIC. Verify zero packet loss during failover.

```bash
cat /proc/net/bonding/bond0
```

---

### Day 33 — DNS: Understanding and Configuring BIND

**Tag:** Networking

**What:** DNS is the phone book of the internet. A SysAdmin must be able to set up authoritative and recursive DNS servers.

**Tasks:**

- Install and configure BIND (`named`) on RHEL
- Create a forward zone file for your internal domain
- Create a reverse zone (PTR records)
- Test with `dig`, `nslookup`, `host`
- Configure a secondary (slave) DNS server
- Understand DNSSEC basics

**Real-world challenge:** Set up an internal DNS server for `lab.local`. Add A records for server1, server2, db1. Configure your client machines to use it. Verify forward and reverse resolution work.

```bash
dig @192.168.1.10 server1.lab.local A
```

---

### Day 34 — DHCP Server Setup

**Tag:** Networking

**What:** Any internal network needs DHCP. SysAdmins configure and maintain DHCP for workstations and servers.

**Tasks:**

- Install `dhcp-server`, configure `/etc/dhcp/dhcpd.conf`
- Define subnets, ranges, default gateways, DNS servers
- Set static reservations (DHCP by MAC address)
- Configure DHCP failover between two servers
- Read leases in `/var/lib/dhcpd/dhcpd.leases`

**Real-world challenge:** Configure DHCP for subnet 192.168.10.0/24. Create a static reservation for a printer at 192.168.10.200. Verify the correct IP is assigned when a machine with that MAC requests a lease.

```bash
journalctl -u dhcpd -f
```

---

### Day 35 — HTTP/HTTPS with Apache (httpd)

**Tag:** Services

**What:** Apache is still running millions of business applications. SysAdmins deploy, configure, and troubleshoot it.

**Tasks:**

- Install `httpd`, configure `/etc/httpd/conf/httpd.conf`
- Set up a virtual host for a test website
- Enable HTTPS with a self-signed certificate
- Configure access logs and error logs
- Tune worker processes and connection limits

**Real-world challenge:** Host two different websites on the same IP using name-based virtual hosting. One on HTTP, one with HTTPS. Write a redirect rule to force HTTP→HTTPS. Verify both work with `curl`.

```bash
curl -vk https://site1.lab.local
```

---

### Day 36 — Nginx: Reverse Proxy & Load Balancer

**Tag:** Services

**What:** Nginx is the go-to reverse proxy in modern deployments. It sits in front of backend apps to provide load balancing and SSL termination.

**Tasks:**

- Install nginx, configure server blocks
- Set up a reverse proxy to a backend app
- Configure upstream load balancing (round-robin, least_conn)
- SSL termination with nginx
- Access and error log formats

**Real-world challenge:** Set up nginx to load balance between two backend apps on ports 8001 and 8002. Test failover: stop one backend and verify nginx routes all traffic to the other with no errors.

```bash
nginx -t && systemctl reload nginx
```

---

### Day 37 — Email Server Basics: Postfix

**Tag:** Services

**What:** Even without running a full mail server, SysAdmins need to configure Postfix for system email alerts.

**Tasks:**

- Install and configure Postfix as a null client (relay all mail)
- Configure relay to a smarthost (e.g. Gmail SMTP or internal relay)
- Send test email with `mail` command
- Monitor mail queue with `mailq` and `postqueue`
- Read `/var/log/maillog` for delivery troubleshooting

**Real-world challenge:** Configure Postfix to relay all mail through an SMTP relay. Set up a cron job that emails a daily disk usage summary to `user@example.com`. Verify delivery.

```bash
echo 'Disk report' | mail -s 'Daily Disk Report' user@example.com
```

---

### Day 38 — Database Basics: MariaDB Admin

**Tag:** Databases

**What:** Almost every application needs a database. SysAdmins install, configure, back up, and troubleshoot databases.

**Tasks:**

- Install `mariadb-server`, run `mysql_secure_installation`
- Create databases, users, grant permissions
- Back up with `mysqldump`, restore from dump
- Configure binary logging for point-in-time recovery
- Monitor with `SHOW STATUS`, `SHOW PROCESSLIST`

**Real-world challenge:** Create a database `appdb`, create a user `appuser` with only SELECT/INSERT/UPDATE on that db. Populate with test data. Take a full backup. Drop the db. Restore from backup. Verify data integrity.

```bash
mysqldump -u root -p appdb > appdb-backup.sql
```

---

### Day 39 — Containerization with Podman

**Tag:** Containers

**What:** RHEL uses Podman, not Docker. It runs rootless containers and is now standard in enterprise Linux.

**Tasks:**

- Pull and run containers with `podman run`
- Build container images with Containerfiles
- Podman volumes and network configuration
- Rootless containers — why they matter for security
- Generate systemd unit files from containers with `podman generate systemd`

**Real-world challenge:** Deploy a MariaDB container with Podman, mount a persistent volume for data, expose port 3306, and generate a systemd unit to start it automatically on boot.

```bash
podman generate systemd --name mariadb-app > /etc/systemd/system/mariadb-app.service
```

---

### Day 40 — Week 6 Project: Production Three-Tier App

**Tag:** Project

**What:** Real world: deploy a 3-tier web app (nginx → app server → MariaDB) across multiple VMs.

**Tasks:**

- VM1: nginx reverse proxy with SSL
- VM2: application server
- VM3: MariaDB database
- Configure firewalld to only allow required ports between tiers
- Test full request flow end to end

**Real-world challenge:** Simulate a database connection failure. Observe the app's behavior. Implement a cron-based health check that alerts (logs to syslog) when the DB is unreachable. Document the full architecture.

```bash
systemctl is-active mariadb || logger -p user.crit 'DATABASE DOWN: mariadb unreachable'
```

---

### Day 41 — Centralized Logging with rsyslog

**Tag:** Logging

**What:** In production environments with many servers, all logs flow to a central log server for analysis and retention.

**Tasks:**

- Configure rsyslog server to accept logs on UDP/TCP 514
- Configure clients to forward all logs to the server
- Create separate log files per host or facility
- Test log forwarding and verify receipt
- Understand log rotation for centralized logs

**Real-world challenge:** Set up a central rsyslog server. Configure two client VMs to forward logs. Create rules on the server to write each client's logs to `/var/log/hosts/<hostname>.log`. Test by generating events on clients.

```bash
logger -p local0.info 'Test message from client1'
```

---

### Day 42 — Monitoring with Zabbix

**Tag:** Monitoring

**What:** Production environments require monitoring. SysAdmins configure and maintain monitoring systems.

**Tasks:**

- Install Zabbix agent on RHEL hosts
- Configure host monitoring: CPU, memory, disk, services
- Create alerts for threshold breaches
- Understand active vs passive checks
- Write a custom check script

**Real-world challenge:** Create a custom Zabbix item that monitors the count of failed SSH logins in the last 5 minutes and triggers an alert if it exceeds 10. This simulates brute-force detection.

```bash
grep 'Failed password' /var/log/secure | awk -v d="$(date --date='5 min ago' '+%b %d %H:%M')" '$0>d' | wc -l
```

---

### Day 43 — Ansible Basics: Infrastructure as Code

**Tag:** Automation

**What:** Manual configuration doesn't scale. Ansible lets you manage hundreds of servers with playbooks.

**Tasks:**

- Install Ansible, configure inventory file
- Ad-hoc commands: `ansible all -m ping`
- Write a playbook to install and configure httpd
- Use variables, handlers, and templates (Jinja2)
- Idempotency — understand why it matters

**Real-world challenge:** Write an Ansible playbook that installs httpd, deploys a config template, enables and starts the service, opens port 80 in firewalld. Run it on 3 VMs. Verify idempotency by running it twice.

```bash
ansible-playbook -i inventory webserver.yml --check
```

---

### Day 44 — Ansible Roles & Ansible Galaxy

**Tag:** Automation

**What:** Roles organize playbooks into reusable components. This is how real Ansible projects are structured.

**Tasks:**

- Create a role with `ansible-galaxy init`
- Role directory structure: tasks, handlers, vars, templates, defaults
- Use community roles from Ansible Galaxy
- Pass variables to roles and override defaults
- Write a `site.yml` that applies multiple roles to multiple groups

**Real-world challenge:** Create a `base_server` role that applies your Day 20 hardening standard. Create a `webserver` role for Apache. Deploy both with a single playbook to your VMs.

```bash
ansible-galaxy init roles/base_server
```

---

### Day 45 — Git for SysAdmins

**Tag:** Tools

**What:** All infrastructure configs, scripts, and Ansible playbooks should be in version control.

**Tasks:**

- Git init, add, commit, log, diff
- Branches: create, switch, merge, handle conflicts
- Remote repos: push, pull, clone
- `.gitignore` for secrets and temp files
- Never commit credentials or private keys

**Real-world challenge:** Create a Git repo for all your scripts and Ansible playbooks from Phases 1 and 2. Write a pre-commit hook that rejects commits if a file contains a string matching a private key pattern.

```bash
git log --oneline --graph --all
```

---

## Phase 3 — Networking & Security (Days 46–65)

---

### Day 46 — TCP/IP Deep Dive for SysAdmins

**Tag:** Networking

**What:** When network problems occur, you need to read packets. Understanding TCP/IP at the byte level is essential.

**Tasks:**

- TCP 3-way handshake, states (SYN_SENT, ESTABLISHED, TIME_WAIT)
- Use `tcpdump` to capture and analyze packets
- Use `ss -s` for socket statistics and `ss -tnp` for connections
- Read `/proc/net/tcp` for raw connection data
- Understand MTU, fragmentation, and jumbo frames

**Real-world challenge:** Capture an HTTP connection with `tcpdump`. Identify the SYN, SYN-ACK, ACK sequence. Extract the HTTP headers. Save the pcap and analyze with `tcpdump -r`. Automate: capture 100 packets, then analyze.

```bash
tcpdump -i eth0 -w /tmp/capture.pcap -c 100 'tcp port 80'
```

---

### Day 47 — iptables & nftables Under the Hood

**Tag:** Security

**What:** `firewalld` is a frontend. SysAdmins must understand the underlying netfilter rules it generates.

**Tasks:**

- List current iptables rules: `iptables -L -n -v`
- Understand chains: INPUT, OUTPUT, FORWARD
- Write raw iptables rules to block/allow traffic
- Introduction to nftables (RHEL 9+)
- Understand PREROUTING/POSTROUTING for NAT/masquerading

**Real-world challenge:** Without using firewalld, write iptables rules that allow SSH (22), HTTP (80), HTTPS (443), reject everything else. Save rules to `/etc/sysconfig/iptables`. Test that a port scan shows only your allowed ports.

```bash
iptables -A INPUT -p tcp --dport 22 -j ACCEPT && iptables -A INPUT -j DROP
```

---

### Day 48 — VPN Setup with WireGuard

**Tag:** Networking

**What:** VPNs connect remote offices and remote workers securely. WireGuard is modern, simple, and fast.

**Tasks:**

- Install `wireguard-tools`, generate key pairs
- Configure `wg0` interface with `[Interface]` and `[Peer]` sections
- Enable IP forwarding: `net.ipv4.ip_forward=1`
- Route traffic through the VPN tunnel
- Bring up/down with `wg-quick up/down wg0`

**Real-world challenge:** Connect two VMs across different subnets via WireGuard. Verify they can ping each other's internal IPs. Then route all traffic from VM2 through VM1's internet connection (full tunnel mode).

```bash
wg show wg0
```

---

### Day 49 — OpenVPN Server Setup

**Tag:** Networking

**What:** OpenVPN is widely used in enterprises for remote access. SysAdmins manage PKI and client configs.

**Tasks:**

- Set up a PKI with Easy-RSA (CA, server cert, client certs)
- Configure OpenVPN server on UDP 1194
- Configure a client and test connectivity
- Revoke a certificate — simulate terminating an employee's access
- Push routes and DNS to clients

**Real-world challenge:** Set up OpenVPN. Connect a client. Verify traffic flows through the tunnel. Then revoke the client certificate and confirm they can no longer connect — within 5 minutes of the revocation decision.

```bash
./easyrsa revoke client1 && ./easyrsa gen-crl
```

---

### Day 50 — Load Balancing with HAProxy

**Tag:** Services

**What:** HAProxy is the industry standard load balancer in enterprise Linux environments.

**Tasks:**

- Install `haproxy`, configure `/etc/haproxy/haproxy.cfg`
- Set up a frontend and backend pool
- Health checks: configure active and passive checks
- ACL rules to route traffic based on URL path or host
- HAProxy stats page for real-time monitoring
- SSL offloading at the load balancer

**Real-world challenge:** Configure HAProxy to balance traffic between 3 backend web servers. Simulate one server going down. Verify HAProxy removes it from rotation automatically. Add session persistence (sticky sessions).

```bash
echo 'show stat' | socat /var/run/haproxy/admin.sock stdio
```

---

### Day 51 — LDAP & Active Directory Integration

**Tag:** Auth

**What:** Enterprise Linux systems authenticate against Active Directory or LDAP. This is standard in any company environment.

**Tasks:**

- Join RHEL to a Windows Active Directory domain with `realm join`
- Configure `sssd.conf` for AD authentication
- Test: `getent passwd username` shows AD users
- Set up home directory creation on first login
- Control Linux sudo access via AD groups

**Real-world challenge:** Join your RHEL VM to a Samba AD (or FreeIPA domain). Log in with an AD account. Verify sudo access works based on group membership. Test that a disabled AD account cannot log in.

```bash
realm join --user=Administrator ad.lab.local
```

---

### Day 52 — FreeIPA: Enterprise Identity Management

**Tag:** Auth

**What:** FreeIPA is the Red Hat identity solution. It integrates DNS, Kerberos, LDAP, and certificate management.

**Tasks:**

- Install FreeIPA server on a RHEL VM
- Create users, groups, host entries, and sudo rules in IPA
- Enroll client machines with `ipa-client-install`
- Centralized sudo rules via IPA
- One-time password (OTP) setup for 2FA

**Real-world challenge:** Set up FreeIPA. Create a sudo rule that allows the `dba` group to run only `mysql` on DB servers. Enroll a client. Log in as a DBA user and verify only the permitted command works.

```bash
ipa-client-install --mkhomedir --server=ipa.lab.local --domain=lab.local
```

---

### Day 53 — Certificate Management & PKI

**Tag:** Security

**What:** TLS certificates secure web traffic. SysAdmins manage internal CAs and certificate lifecycles.

**Tasks:**

- Create a self-signed CA with OpenSSL
- Sign server certificates with your CA
- Deploy certs to Apache and Nginx
- Understand: DV vs OV vs EV, SANs, wildcard certs
- Monitor cert expiry dates — automate expiry alerting
- Use certbot/ACME for Let's Encrypt certs

**Real-world challenge:** Build an internal CA. Issue certificates for `web.lab.local` and `db.lab.local`. Deploy to services. Write a cron script that checks all deployed cert expiry dates and alerts 30 days before expiry.

```bash
openssl x509 -enddate -noout -in /etc/ssl/certs/web.lab.local.crt
```

---

### Day 54 — Intrusion Detection with AIDE & auditd

**Tag:** Security

**What:** Security monitoring detects unauthorized changes. AIDE monitors filesystem integrity. auditd tracks system calls.

**Tasks:**

- Install AIDE, run `aide --init` to create a baseline
- Run `aide --check` to detect changes
- Configure auditd rules to watch sensitive files and syscalls
- Use `ausearch` to query audit events
- Generate audit reports with `aureport`

**Real-world challenge:** Configure AIDE to monitor `/etc` and `/bin`. Make a change. Run an AIDE check and observe the alert. Then configure an auditd rule to log all access to `/etc/sudoers`. Generate an access attempt and find it in the audit log.

```bash
ausearch -f /etc/sudoers -i | tail -20
```

---

### Day 55 — Fail2ban: Automated IP Blocking

**Tag:** Security

**What:** Fail2ban reads log files and automatically blocks IPs performing brute-force attacks. Standard on any public-facing server.

**Tasks:**

- Install fail2ban, configure `/etc/fail2ban/jail.local`
- Set SSH jail: `maxretry`, `bantime`, `findtime`
- Create a custom jail for a web app log
- Test: generate failed logins and watch the ban
- Whitelist your own IP so you can't lock yourself out

**Real-world challenge:** Configure fail2ban to ban IPs with more than 5 failed SSH attempts in 10 minutes for 1 hour. Simulate an attack. Verify the ban with `fail2ban-client status sshd`. Then manually unban your IP.

```bash
fail2ban-client set sshd unbanip 192.168.1.100
```

---

### Day 56 — OpenSCAP: Compliance Scanning

**Tag:** Security

**What:** Enterprise security requires compliance with CIS benchmarks or STIG profiles. OpenSCAP automates this.

**Tasks:**

- Install `scap-security-guide` and `openscap-scanner`
- Run a CIS scan on your RHEL system
- Read the HTML report — understand Pass/Fail/Notchecked
- Remediate the top 5 failing controls manually
- Run an automated remediation with `oscap xccdf eval --remediate`

**Real-world challenge:** Run a full CIS RHEL scan. Pick the 5 most critical failures. Remediate them manually. Re-run the scan and show the improvement in the report.

```bash
oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis --results scan.xml --report report.html /usr/share/xml/scap/ssg/content/ssg-rhel9-ds.xml
```

---

### Day 57 — Kernel Hardening & sysctl Security

**Tag:** Security

**What:** Kernel parameters control network stack behavior and can mitigate entire classes of attacks.

**Tasks:**

- SYN flood protection: `tcp_syncookies`
- Disable IP source routing and ICMP redirects
- Enable reverse path filtering (`rp_filter`)
- Disable core dumps for setuid programs
- Restrict dmesg access and kernel pointer exposure
- Apply settings persistently via `/etc/sysctl.d/99-security.conf`

**Real-world challenge:** Apply a full kernel hardening sysctl profile. Verify each setting is applied. Write a compliance-check script that reports any values deviating from your hardened baseline.

```bash
sysctl -p /etc/sysctl.d/99-security.conf
```

---

### Day 58 — Vulnerability Scanning with OpenVAS

**Tag:** Security

**What:** Knowing your vulnerabilities before an attacker does is the foundation of security. Periodic scanning is mandatory.

**Tasks:**

- Install and configure OpenVAS (GVM) on your lab network
- Run a full vulnerability scan against your RHEL VMs
- Read and prioritize findings by CVSS score
- Remediate a critical finding (patch or configure)
- Schedule recurring scans

**Real-world challenge:** Scan your web server VM. Identify the top 3 critical vulnerabilities. For each: document the CVE, find the RHEL advisory, apply the fix, rescan to verify remediation.

```bash
gvm-cli socket --gmp-username admin --gmp-password admin --xml '<get_tasks/>'
```

---

### Day 59 — Network Traffic Analysis & Troubleshooting

**Tag:** Networking

**What:** When connectivity fails in production, you need to isolate the problem methodically: Layer 1 → 7.

**Tasks:**

- OSI model troubleshooting methodology
- `ping`, `traceroute`, `mtr` for path analysis
- `netstat`/`ss` for connection and socket inspection
- Use `tcpdump` to diagnose application protocol issues
- Bandwidth testing with `iperf3`

**Real-world challenge:** Simulate a network problem: block ICMP at the firewall. Diagnose connectivity to a web server without ping working. Use `curl`, `telnet`, `traceroute`, `tcpdump` to isolate the issue. Document your methodology.

```bash
curl -v --connect-timeout 5 http://server2.lab.local 2>&1 | head -30
```

---

### Day 60 — Netflow & Bandwidth Monitoring

**Tag:** Networking

**What:** Knowing who is consuming bandwidth is critical in production networks. Netflow/IPFIX provides this visibility.

**Tasks:**

- Install ntopng or nfdump
- Configure interface monitoring
- Identify top talkers by IP, protocol, port
- Baseline normal traffic patterns
- Alert on anomalies (large data transfers, unexpected ports)

**Real-world challenge:** Identify the top 5 network connections by bandwidth over a 10-minute window. Simulate a data exfiltration (large file transfer) and detect it in your monitoring tool.

```bash
ntopng -i eth0 -w 3000
```

---

### Day 61 — IPv6 Administration

**Tag:** Networking

**What:** IPv6 is no longer optional. Enterprise networks are running dual-stack and SysAdmins must configure it confidently.

**Tasks:**

- Understand IPv6 address types: global unicast, link-local, loopback
- Configure a static IPv6 address with `nmcli`
- Understand /64 prefix and SLAAC vs DHCPv6
- `ip -6 addr`, `ip -6 route`, `ping6`, `traceroute6`
- Configure firewalld for IPv6

**Real-world challenge:** Assign your RHEL VM a static IPv6 address in the 2001:db8:1::/64 range. Configure your web server to listen on IPv6. Verify with `curl` over IPv6. Write a firewalld rule allowing only IPv6 HTTPS.

```bash
curl -6 https://[2001:db8:1::10]/
```

---

### Day 62 — Time Synchronization: NTP & Chrony

**Tag:** Services

**What:** Incorrect time breaks SSL, Kerberos, distributed logging, and cron. Time sync is critical infrastructure.

**Tasks:**

- Configure chrony as NTP server and client
- `chronyc sources -v` to verify sync
- Configure firewalld for NTP (UDP 123)
- Set up an internal NTP hierarchy: public servers → internal stratum 2 → clients
- Force immediate sync with `chronyc makestep`

**Real-world challenge:** Set up a hierarchical NTP: one VM syncs from `pool.ntp.org` and serves as an internal NTP server. Configure 5 other VMs to sync from it. Write a monitoring script that checks NTP sync status on all hosts.

```bash
chronyc tracking | grep 'System time'
```

---

### Day 63 — SNMP Monitoring

**Tag:** Monitoring

**What:** SNMP is used by network monitoring systems (NMS) to poll devices and servers for metrics.

**Tasks:**

- Install `net-snmp`, configure `/etc/snmp/snmpd.conf`
- Configure community strings and access controls
- Use `snmpwalk` and `snmpget` to query your host
- Configure SNMPv3 (authentication + encryption, not v2c)
- Expose custom metrics via SNMP extend

**Real-world challenge:** Configure SNMPv3 on your RHEL server. Create a custom OID that returns current disk usage percentage. Query it from another host.

```bash
snmpget -v3 -l authPriv -u snmpuser -a SHA -A authpass -x AES -X privpass server1 .1.3.6.1.4.1.2021.9.1.9.1
```

---

### Day 64 — Samba: File Sharing with Windows

**Tag:** Services

**What:** Mixed Windows/Linux environments use Samba for file sharing. SysAdmins configure and troubleshoot it.

**Tasks:**

- Install Samba, configure `/etc/samba/smb.conf`
- Create shares with specific permissions
- Integrate with Active Directory using winbind
- Test Windows → Linux access with `smbclient`
- SELinux contexts for Samba shares: `samba_share_t`
- Configure firewalld for Samba ports

**Real-world challenge:** Set up a Samba share `/data/dept` accessible to members of the `dept` group. Verify SELinux context is correct. Confirm from a Windows client.

```bash
smbclient //server1/dept -U aduser
```

---

### Day 65 — Phase 3 Project: DMZ Design & Implementation

**Tag:** Project

**What:** Real world: design a DMZ for a company's web-facing services. This is a real architecture task.

**Tasks:**

- Design 3-zone network: Internet-facing DMZ, internal LAN, management
- Deploy nginx in DMZ as reverse proxy
- Backend app server in internal LAN
- Configure firewalld on all VMs to enforce zone boundaries
- Document the firewall rule matrix

**Real-world challenge:** Implement the DMZ. Verify: internet zone can only reach nginx on 80/443. Nginx can only reach the app on port 8080. The app can only reach the DB on port 3306. No zone can bypass these rules. Document with a diagram.

```bash
firewall-cmd --list-all-zones
```

---

## Phase 4 — Advanced Services & Storage (Days 66–80)

---

### Day 66 — Kubernetes on RHEL: SysAdmin Perspective

**Tag:** Containers

**What:** Kubernetes is now standard. SysAdmins provision nodes, manage kubelet, and troubleshoot infrastructure issues.

**Tasks:**

- Install a single-node k8s cluster (k3s or minikube on RHEL)
- Understand node roles: control plane vs worker
- `systemctl` management of kubelet, containerd
- Inspect `/var/log/containers` and `kubectl logs`
- Resource requests/limits — how they map to cgroups

**Real-world challenge:** Deploy a containerized web app on Kubernetes. Simulate a node running out of disk space. Observe pod eviction. Add a local storage class and fix the issue. Document the recovery procedure.

```bash
kubectl describe node | grep -A5 Conditions
```

---

### Day 67 — Ceph Storage Basics

**Tag:** Storage

**What:** Ceph is the storage backbone of OpenStack and many enterprise setups. SysAdmins deploy and manage OSD nodes.

**Tasks:**

- Understand: MON, OSD, MDS, RGW components
- Deploy a minimal 3-node Ceph cluster with `cephadm`
- Create pools and map RBD block devices
- Mount CephFS as a distributed filesystem
- Monitor cluster health with `ceph status` and `ceph osd tree`

**Real-world challenge:** Deploy Ceph with 3 OSDs. Create an RBD image. Map it, create a filesystem, mount it. Simulate an OSD failure. Verify the cluster goes into degraded state and recovers when the OSD comes back.

```bash
ceph osd out 0 && ceph status
```

---

### Day 68 — iSCSI: Block Storage Over the Network

**Tag:** Storage

**What:** iSCSI presents block storage over TCP/IP. Used in SANs, virtualization environments, and database clusters.

**Tasks:**

- Set up an iSCSI target with `targetcli` on RHEL
- Configure an iSCSI initiator on a client
- Discover and login to targets with `iscsiadm`
- Create filesystem on iSCSI device and mount
- Configure multipath (`multipathd`) for redundancy

**Real-world challenge:** Set up iSCSI between two VMs. On the client, create a partition, format with XFS, mount. Simulate a network interruption. Verify multipath handles failover. Test that data persists after failover.

```bash
iscsiadm -m node -T iqn.2024-01.lab.local:storage -p 192.168.1.10 --login
```

---

### Day 69 — Stratis Storage Management

**Tag:** Storage

**What:** Stratis is RHEL's new storage management layer — it simplifies LVM+XFS management with a higher-level API.

**Tasks:**

- Install `stratisd` and `stratis-cli`
- Create a Stratis pool from one or more block devices
- Create filesystems within the pool
- Take snapshots and explore thin provisioning
- Monitor pool status and available capacity

**Real-world challenge:** Create a Stratis pool. Create a filesystem for `/data`. Take a snapshot before deploying a change. Make the change, break something, restore from snapshot. Verify data is back.

```bash
stratis snapshot create data_pool data_fs backup_snapshot
```

---

### Day 70 — High Availability with Pacemaker & Corosync

**Tag:** HA

**What:** High availability clusters prevent single points of failure. Pacemaker/Corosync are the standard on RHEL.

**Tasks:**

- Install `pcs`, `pacemaker`, `corosync` on two RHEL nodes
- Create a cluster: `pcs cluster setup`, `pcs cluster start`
- Configure a VIP (virtual IP) resource
- Configure a service resource (httpd) with colocation constraint
- Test failover: stop one node and verify the VIP moves

**Real-world challenge:** Build a 2-node HA cluster with a floating VIP and httpd. Pull the plug on the active node. Verify the VIP moves to the passive node within 30 seconds and httpd is serving requests.

```bash
pcs status && pcs resource move httpd-resource node2
```

---

### Day 71 — Keepalived: VRRP for High Availability

**Tag:** HA

**What:** Keepalived uses VRRP to move virtual IPs between servers — lighter than Pacemaker for simple HA use cases.

**Tasks:**

- Install keepalived on two servers
- Configure MASTER and BACKUP nodes with a shared VIP
- Priority and preemption configuration
- Health check scripts that trigger failover
- Monitor with `journalctl -u keepalived -f`

**Real-world challenge:** Deploy two nginx servers behind Keepalived. Pull the MASTER. Verify the VIP moves to BACKUP in under 3 seconds. Bring MASTER back and verify it reclaims the VIP (preemption).

```bash
ip addr show | grep '192.168.1.100'
```

---

### Day 72 — DRBD: Distributed Replicated Block Device

**Tag:** HA

**What:** DRBD mirrors a block device across two servers in real time. It's RAID 1 over the network — used in HA database clusters.

**Tasks:**

- Install DRBD, configure `/etc/drbd.d/r0.res`
- Create a DRBD resource and initialize both nodes
- Monitor sync progress with `drbdadm status`
- Integrate with Pacemaker for automatic promotion
- Test split-brain scenarios and recovery

**Real-world challenge:** Set up DRBD mirroring `/data` between two VMs. Write continuously to the primary. Simulate primary failure. Promote secondary. Verify data is intact and current. Document the promotion procedure.

```bash
drbdadm primary --force r0 && mount /dev/drbd0 /data
```

---

### Day 73 — Virtualization with KVM & libvirt

**Tag:** Virtualization

**What:** RHEL supports KVM hypervisor natively. Many companies run private clouds on KVM. SysAdmins manage VMs daily.

**Tasks:**

- Verify KVM support: `lscpu | grep Virtualization`, `kvm-ok`
- Install `qemu-kvm`, `libvirt`, `virt-manager`
- Create VMs from CLI with `virt-install`
- Clone, snapshot, and restore VMs with `virsh`
- Manage storage pools and virtual networks

**Real-world challenge:** Create a RHEL VM using `virt-install` (CLI only, no GUI). Take a live snapshot before a risky change. Make a change that breaks the VM. Revert to snapshot. Automate: write a script that snapshots all VMs daily.

```bash
virsh snapshot-create-as myvm 'before-change' --disk-only --atomic
```

---

### Day 74 — Packer & VM Image Building

**Tag:** Automation

**What:** Immutable infrastructure requires building standardized golden images. Packer automates this.

**Tasks:**

- Install Packer, understand template structure
- Build a RHEL/CentOS KVM image with Packer + Kickstart
- Post-processor: convert to QCOW2 format
- Embed Ansible provisioning in Packer build
- Version your images: embed build date in image name

**Real-world challenge:** Build a Packer image with your Day 20 hardening baseline baked in. Deploy a VM from this image. Run your hardening compliance script and verify it's already compliant out of the box.

```bash
packer build -only=qemu.rhel-base rhel-base.pkr.hcl
```

---

### Day 75 — Terraform for On-Prem Infrastructure

**Tag:** Automation

**What:** Infrastructure as Code with Terraform manages RHEL VMs, storage, and networking declaratively.

**Tasks:**

- Install Terraform, understand provider / resource / state
- Use the libvirt provider to create KVM VMs
- Terraform plan, apply, destroy workflow
- State management and remote backends
- Manage network bridges and disk images

**Real-world challenge:** Use Terraform to provision a 3-VM lab: 1 load balancer, 2 web servers — all with your golden image. Make it idempotent. Destroy and redeploy to verify repeatability. Total rebuild under 5 minutes.

```bash
terraform apply -auto-approve
```

---

### Day 76 — CI/CD for Infrastructure

**Tag:** Automation

**What:** Infrastructure changes go through pipelines just like code. Automated testing prevents outages.

**Tasks:**

- Set up Gitea or GitLab CE on a RHEL VM
- Configure CI/CD pipeline with GitLab Runner
- Pipeline stages: lint Ansible (`ansible-lint`), test, deploy
- Gating: only deploy if tests pass
- Rollback: revert playbook run on failure

**Real-world challenge:** Create a pipeline that runs `ansible-lint` on commit, deploys to a test VM, runs a health check script, and only deploys to production on merge to main. Trigger it with a `git push`.

```bash
ansible-lint playbooks/ && ansible-playbook -i inventory webserver.yml
```

---

### Day 77 — Prometheus & Grafana Monitoring Stack

**Tag:** Monitoring

**What:** Prometheus + Grafana is the modern observability stack. SysAdmins deploy and maintain it for production infrastructure.

**Tasks:**

- Install Prometheus and `node_exporter` on RHEL
- Configure scrape targets for multiple hosts
- PromQL basics: `rate()`, `avg_over_time()`, `histogram_quantile()`
- Install Grafana, connect Prometheus as data source
- Import a Linux dashboard, create custom alerts

**Real-world challenge:** Create a Grafana alert that fires when: (1) any host's disk usage exceeds 85%, (2) CPU load exceeds 4 for 5 minutes. Configure the alert to send to a Slack channel or email. Test both alerts.

```bash
curl -s http://localhost:9090/metrics | grep node_filesystem_avail
```

---

### Day 78 — ELK Stack: Centralized Log Analysis

**Tag:** Monitoring

**What:** The ELK stack (Elasticsearch, Logstash, Kibana) ingests and visualizes logs from all servers.

**Tasks:**

- Install Elasticsearch and Kibana on RHEL
- Configure Logstash to receive rsyslog input
- Create index patterns and parse fields
- Build a Kibana dashboard for SSH login events
- Create alerts for security events (failed logins, sudo usage)

**Real-world challenge:** Ingest logs from 3 servers into ELK. Build a security dashboard showing: failed SSH logins per hour, sudo usage by user, top source IPs. Create a Watcher alert for SSH brute force (>20 failures in 5 min).

```bash
curl -XGET 'localhost:9200/_cat/indices?v'
```

---

### Day 79 — Disaster Recovery Planning & Testing

**Tag:** HA

**What:** DR is only real if you test it. SysAdmins must document and regularly rehearse recovery procedures.

**Tasks:**

- Document RTO (Recovery Time Objective) and RPO for each service
- Create runbooks for: server rebuild, database restore, NFS recovery
- Test full restore of a VM from backup (time it)
- Simulate a datacenter power event — all VMs down simultaneously
- Validate backup integrity with test restores monthly

**Real-world challenge:** Without warning, simulate a critical server failure. Using only your runbook, restore the service from backup. Measure time to restore. If it exceeds your RTO, identify the bottleneck and fix it.

```bash
time rsync -avz backup@backupserver:/backup/$(date +%Y-%m-%d)/etc /tmp/restore-test/
```

---

### Day 80 — Phase 4 Project: Full HA Web Platform

**Tag:** Project

**What:** Real world: deploy a fully redundant web platform with no single point of failure.

**Tasks:**

- HAProxy load balancer with Keepalived VIP
- 2 × Apache web servers with shared NFS content
- HA MariaDB with DRBD + Pacemaker
- Centralized logging to ELK
- Full monitoring in Prometheus/Grafana with alerts

**Real-world challenge:** Document an SLA for your platform. Simulate each component failing one at a time. Verify the platform stays up during each failure. Record actual availability. Produce a 1-page architecture document.

```bash
while true; do curl -s -o /dev/null -w '%{http_code}' http://192.168.1.100/; sleep 1; done
```

---

## Phase 5 — Automation, Production & Mastery (Days 81–100)

---

### Day 81 — Python for SysAdmins

**Tag:** Scripting

**What:** Bash has limits. Python handles complex data processing, API calls, and structured automation.

**Tasks:**

- Python basics: file I/O, dictionaries, lists, exceptions
- `subprocess` module to run system commands
- `paramiko` for SSH automation across hosts
- `requests` for REST API calls (monitoring systems, CMDB)
- `argparse` for building proper CLI tools

**Real-world challenge:** Write a Python tool that SSHs into a list of servers (from a YAML file), checks disk usage, and produces a colored report (green/yellow/red based on thresholds). Handle 5+ servers in parallel with threading.

```bash
python3 disk-report.py --hosts hosts.yaml --warning 75 --critical 90
```

---

### Day 82 — Advanced Ansible: Dynamic Inventory & Vault

**Tag:** Automation

**What:** Real Ansible deployments use dynamic inventory from CMDBs and Ansible Vault for secrets management.

**Tasks:**

- Write a dynamic inventory script (Python) that queries your hosts
- `ansible-vault encrypt_string` for secrets in playbooks
- Ansible Vault with separate secrets file
- Callback plugins for logging and notifications
- `ansible-pull` for decentralized deployments

**Real-world challenge:** Convert your static inventory to a dynamic one that reads from a YAML CMDB file. Encrypt all passwords with Ansible Vault. Deploy your full stack using the new dynamic inventory. Verify no secrets are in plaintext.

```bash
ansible-playbook site.yml -i inventory.py --vault-password-file ~/.vault_pass
```

---

### Day 83 — Packer + Ansible + Terraform Pipeline

**Tag:** Automation

**What:** The full IaC pipeline: build a hardened image, provision config with Ansible, deploy with Terraform.

**Tasks:**

- Packer builds golden image (RHEL base)
- Ansible inside Packer applies baseline config
- Terraform provisions VMs from the image
- Ansible post-provisioning configures the role (web/db/lb)
- Full pipeline triggered by git tag

**Real-world challenge:** Create a one-command deploy: `git tag v1.0` → triggers Packer build → Ansible provisions → Terraform deploys 3-node cluster. Total time from tag to running service under 15 minutes.

```bash
./deploy.sh v1.0
```

---

### Day 84 — Secrets Management with HashiCorp Vault

**Tag:** Security

**What:** Hardcoded passwords in configs are a security disaster. HashiCorp Vault provides dynamic secrets and centralized management.

**Tasks:**

- Install and initialize HashiCorp Vault
- Enable KV secrets engine, store database credentials
- Dynamic secrets: Vault generates a temporary MariaDB user on demand
- Integrate Vault with Ansible and applications
- Vault policies: limit who can access which secrets

**Real-world challenge:** Migrate your MariaDB credentials from Ansible Vault to HashiCorp Vault. Configure the app to fetch credentials at runtime. Verify the credentials are never stored on disk. Rotate the root DB password — app should auto-adapt.

```bash
vault kv get secret/db/mariadb
```

---

### Day 85 — Linux Namespaces & cgroups

**Tag:** Internals

**What:** Containers are built on namespaces and cgroups. Understanding the primitives makes you better at debugging containers.

**Tasks:**

- `unshare` to create isolated namespaces manually
- `nsenter` to enter a running container's namespace
- cgroupv2 hierarchy in `/sys/fs/cgroup`
- Set CPU and memory limits with cgroups directly
- Systemd slices and scopes for cgroup management

**Real-world challenge:** Manually create a process isolated with its own PID, UTS, and mount namespaces (no Docker/Podman). Set a 100MB memory limit with cgroups. Verify the process cannot see host processes and is killed when exceeding the memory limit.

```bash
unshare --pid --mount --uts --fork bash
```

---

### Day 86 — eBPF & Modern Observability

**Tag:** Internals

**What:** eBPF lets you trace anything in the kernel without modifying kernel code. It's the future of Linux observability.

**Tasks:**

- Install `bcc-tools` or `bpftrace` on RHEL
- Use `execsnoop` to trace all process executions
- Use `opensnoop` to trace file opens
- Use `tcptracer` for network connection events
- Write a simple bpftrace one-liner to profile a syscall

**Real-world challenge:** Use eBPF tools to answer: which processes are opening `/etc/passwd`? Which processes are making DNS queries? Which process is causing the most context switches? Produce a 5-minute trace report.

```bash
bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'
```

---

### Day 87 — Performance Tuning: Production Workloads

**Tag:** Performance

**What:** Tuning a system for a specific workload (database, web, HPC) requires a methodical approach.

**Tasks:**

- RHEL tuned profiles and creating custom profiles
- NUMA awareness: `numactl` and NUMA topology
- CPU pinning for latency-sensitive workloads
- Huge pages for Oracle/PostgreSQL
- I/O scheduler selection (`mq-deadline` vs `none` for SSD/NVMe)
- Network: interrupt affinity with `set_irq_affinity`

**Real-world challenge:** Benchmark a MariaDB workload with `sysbench` before tuning. Apply the database tuned profile and manual tuning (huge pages, swappiness, I/O scheduler). Benchmark again. Document the improvement in TPS.

```bash
tuned-adm profile throughput-performance && sysbench oltp_read_write --mysql-user=root run
```

---

### Day 88 — RHEL Satellite / Subscription Manager

**Tag:** Enterprise

**What:** Red Hat Satellite manages RHEL subscriptions, patching, and software across hundreds of servers.

**Tasks:**

- Register a system with `subscription-manager`
- Understand content views, lifecycle environments, activation keys
- Set up patch management: apply errata by severity
- Compliance reporting in Satellite
- Provision new VMs from Satellite using Kickstart + Discovery

**Real-world challenge:** Register 3 VMs to a Satellite server (or use the Red Hat CDN). Create a lifecycle: Dev → QA → Prod. Promote a patch through the lifecycle. Verify Dev gets it first, Prod last. Simulate an emergency patch deployment to Prod.

```bash
subscription-manager register --org=MyOrg --activationkey=rhel-base
```

---

### Day 89 — Patch Management Strategy

**Tag:** Enterprise

**What:** Unpatched systems are the #1 cause of breaches. SysAdmins own the patch process.

**Tasks:**

- Classify systems: critical/standard/legacy patching cadence
- Test patches in Dev before Prod (staged rollout)
- Automate patch application with `dnf-automatic` or Ansible
- Track installed security advisories: `dnf updateinfo list sec`
- Rollback a bad patch with `dnf history undo N`

**Real-world challenge:** Write a patching runbook for your lab. Deploy critical patches to Dev within 24h, QA within 3 days, Prod within 7 days. Automate with Ansible. Simulate a patch breaking an app — roll back and document the incident.

```bash
dnf updateinfo list security --security | grep Critical
```

---

### Day 90 — Change Management & Documentation

**Tag:** Enterprise

**What:** In a company, every change to production must be documented and reviewed. Undocumented changes cause outages.

**Tasks:**

- Write a change request template (what, why, risk, rollback plan, verification)
- Pre/post change verification checklists
- Runbooks: step-by-step procedures for common tasks
- Post-incident reports (blameless)
- Infrastructure documentation with Netbox or a wiki

**Real-world challenge:** For your Phase 4 HA platform, write complete documentation: architecture diagram, config file locations, backup procedures, common failure scenarios and remediation, escalation contacts. Have someone else try to rebuild it from your docs.

```bash
echo 'Documentation is infrastructure'
```

---

### Day 91 — Incident Response & On-Call Readiness

**Tag:** Enterprise

**What:** Being on-call means diagnosing problems at 3am. A structured methodology prevents panic.

**Tasks:**

- Incident severity classification (P1–P4)
- First 5 minutes checklist: recent changes, monitoring dashboards, logs
- Isolation vs investigation: when to failover vs when to debug
- Communication: stakeholder updates every 15 minutes
- Post-incident: timeline, root cause, action items

**Real-world challenge:** Simulate a P1 incident: your web platform is returning 500 errors. All monitoring shows green. You have 30 minutes to find and fix it. (Deliberately break something and solve it cold.) Document a full incident report.

```bash
journalctl -u httpd --since '30 min ago' | grep -i error | tail -50
```

---

### Day 92 — Advanced SELinux: Writing Policies

**Tag:** Security

**What:** Most admins disable SELinux when it gets in the way. Advanced admins write custom policies to allow exactly what's needed.

**Tasks:**

- Generate a custom SELinux module with `audit2allow`
- Write a `.te` policy file manually
- Compile and load a policy module
- Use `semanage` to manage file contexts, ports, and booleans persistently
- Debug with `setroubleshoot-server` and `sealert`

**Real-world challenge:** Deploy a custom application that SELinux blocks. Instead of disabling SELinux, write a custom policy that allows exactly what it needs and nothing more. Load the module and verify the app runs.

```bash
checkmodule -M -m -o myapp.mod myapp.te && semodule_package -o myapp.pp -m myapp.mod && semodule -i myapp.pp
```

---

### Day 93 — Kerberos: Enterprise Authentication

**Tag:** Auth

**What:** Kerberos is the authentication protocol behind Active Directory and FreeIPA. Understanding it helps debug auth failures.

**Tasks:**

- Understand KDC, tickets, TGT, service tickets
- `kinit`, `klist`, `kdestroy` — managing Kerberos tickets
- Configure a service to use Kerberos (e.g. SSH GSSAPI)
- Kerberized NFS (NFSv4 with `sec=krb5i`)
- Debugging: `KRB5_TRACE` env var for verbose output

**Real-world challenge:** Configure SSH on your RHEL servers to use Kerberos GSSAPI authentication (no passwords, no SSH keys — just Kerberos tickets). Verify login works with a valid TGT and fails when the ticket is expired.

```bash
ssh -o GSSAPIAuthentication=yes -K server1.lab.local
```

---

### Day 94 — Linux Kernel Tuning for Databases

**Tag:** Performance

**What:** Databases are the most demanding workloads. Specific kernel parameters dramatically affect performance.

**Tasks:**

- `vm.dirty_ratio` and `dirty_background_ratio` for I/O throughput
- Transparent huge pages — disable for databases
- NUMA interleaving policy for MariaDB/PostgreSQL
- Filesystem mount options: `noatime`, `barrier=0`
- Disk queue depth and I/O scheduler for NVMe

**Real-world challenge:** Build a MariaDB tuning checklist. Apply each setting, benchmark with `sysbench` before and after. Show a minimum 20% improvement in throughput from baseline to tuned. Document every parameter changed and why.

```bash
sysbench oltp_read_write --tables=10 --table-size=1000000 --mysql-host=localhost run
```

---

### Day 95 — Building an Internal Developer Platform

**Tag:** Enterprise

**What:** SysAdmins increasingly support developers. An IDP provides self-service infrastructure.

**Tasks:**

- Gitea for source control
- Drone CI or Tekton for pipelines
- Harbor for container image registry
- Vault for secrets management
- Automate: developer creates repo → pipeline builds → pushes to Harbor → deploys to k3s

**Real-world challenge:** Build a complete developer workflow: dev pushes code → CI runs → container built → pushed to Harbor → deployed to k3s. From `git push` to running container in under 3 minutes.

```bash
git push origin main && watch kubectl get pods
```

---

### Day 96 — Capacity Planning

**Tag:** Enterprise

**What:** Good SysAdmins plan for future growth. Capacity planning prevents outages caused by running out of resources.

**Tasks:**

- Collect historical CPU, memory, disk, network metrics from Prometheus
- Trend analysis: linear regression on growth metrics
- Plan for 6-month and 12-month horizons
- Write a capacity report for management
- Alert when projected time-to-full is under 30 days

**Real-world challenge:** Using Prometheus metrics, project when your disk will be full based on current growth rate. Write a PromQL query that calculates days until full. Create a Grafana panel showing this. Set an alert for < 30 days.

```bash
predict_linear(node_filesystem_avail_bytes[7d], 30*24*3600) < 0
```

---

### Day 97 — Multi-Site Replication & Geodistribution

**Tag:** Enterprise

**What:** Enterprise deployments span multiple sites. SysAdmins design and manage data replication between sites.

**Tasks:**

- MariaDB Galera cluster for synchronous multi-master replication
- Asynchronous replication for DR site
- WAN-optimized rsync and rsnapshot for file sync
- Site-to-site VPN between labs
- Global load balancing concepts (GeoDNS, Anycast)

**Real-world challenge:** Set up a 2-site architecture: primary site (site-a) with active services, DR site (site-b) with standby replicas. Test failover to site-b. Measure and document the actual RPO (data loss) and RTO (recovery time).

```bash
mysql -e 'SHOW SLAVE STATUS\G' | grep -E 'Running|Behind'
```

---

### Day 98 — Security Incident Response

**Tag:** Security

**What:** When a server is compromised, your response in the first hour determines the outcome.

**Tasks:**

- Initial triage: is the server still compromised?
- Isolate network (block outbound traffic but keep SSH)
- Forensics: `last`, `lastb`, `w`, `who`, `lastlog`
- Find persistence mechanisms: crontabs, systemd units, `.ssh/authorized_keys`
- Memory forensics basics with Volatility
- Chain of custody for legal proceedings

**Real-world challenge:** Simulate a breach: add a backdoor user, add a rogue cron job, add an entry to `.ssh/authorized_keys`. Hand the server to yourself cold. Find all three artifacts using only standard tools. Write an incident report.

```bash
find / -newer /tmp/timestamp -type f -not -path '/proc/*' 2>/dev/null
```

---

### Day 99 — The SysAdmin Job Simulation: Full Day Drill

**Tag:** Project

**What:** A real SysAdmin's day includes planned work, incidents, and requests. This simulates that.

**Schedule:**

- **08:00** — Review overnight alerts from Grafana/Zabbix
- **09:00** — Deploy a change using Ansible (planned)
- **10:30** — Incident: a service is down. Debug and fix it.
- **13:00** — Onboard a new employee (create user, SSH key, groups, sudo)
- **15:00** — Security patch deployment to production
- **17:00** — Write documentation for the day's changes

**Real-world challenge:** Execute the full day schedule above against your real lab environment. Time each task. Write a daily work log as a real SysAdmin would. Identify which tasks you're slow at — those are your training targets.

```bash
echo $(date): Day complete >> /var/log/sysadmin-journal.log
```

---

### Day 100 — Capstone: Build a Production Environment from Scratch

**Tag:** Capstone

**What:** Your final test. Starting from bare RHEL VMs, build a complete production-grade infrastructure platform from memory.

**Build list:**

- FreeIPA (identity management)
- Satellite or subscription-manager (patching)
- Zabbix (monitoring)
- ELK stack (centralized logging)
- HAProxy + Keepalived (load balancing + HA VIP)
- 2 × Apache (web servers)
- MariaDB Galera (database cluster)
- NFS (shared storage)
- Ansible (automation)

**Requirements:**

- All services must have firewalld rules configured
- SELinux must be enforcing on every host
- Centralized authentication via FreeIPA
- Full architecture document written

**Real-world challenge:** Build it all. Run it. Simulate 3 simultaneous failures and recover. Run an OpenSCAP scan and achieve >80% CIS compliance. If you can complete this from memory in under 8 hours — you are ready for a production Linux SysAdmin role.

```bash
echo 'Day 100 complete. You are a Linux SysAdmin.'
```

---

## Quick Reference

|Phase|Days|Focus|
|---|---|---|
|1|1–20|Linux foundations, RHEL internals, users, storage, scripting, SSH, SELinux, firewalld|
|2|21–45|Core admin, NFS, RAID, backups, performance, Ansible, Git|
|3|46–65|Networking, VPNs, HAProxy, LDAP/FreeIPA, PKI, compliance, vulnerability scanning|
|4|66–80|Kubernetes, Ceph, iSCSI, Pacemaker HA, KVM, Terraform, Prometheus, ELK|
|5|81–100|Python automation, advanced Ansible, HashiCorp Vault, eBPF, capacity planning, incident response|

---

_Built for RHEL 10 · Start with Day 1 and do not skip challenges · Every challenge simulates a real company scenario_
