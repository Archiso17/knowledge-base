# Optional: send signal to Tomcat to reopen logs if not using copytruncate

## Breaking Down This Nginx Logrotate Config

This is a **logrotate** configuration file. Let's go through every line:

---

## The File Pattern

```bash
/var/log/nginx/*.log {
```

- Applies these rules to **all `.log` files** inside `/var/log/nginx/`
- e.g. `access.log`, `error.log`

---

## The Directives Explained

```bash
create 0745 nginx root
```

- After rotating, **create a fresh empty log file**
- Permissions: `0745` — owner can read/write/execute, others can read
- Owner: `nginx`, Group: `root`

---

```bash
daily
```

- Rotate logs **once per day**

---

```bash
rotate 10
```

- Keep the last **10 rotated files**, then delete older ones
- So you'll have: `access.log`, `access.log.1`, `access.log.2` ... `access.log.10`

---

```bash
missingok
```

- If the log file **doesn't exist**, don't throw an error — just skip it

---

```bash
notifempty
```

- **Don't rotate** if the log file is empty — no point rotating a blank file

---

```bash
compress
```

- **Compress** rotated files using gzip → `access.log.2.gz`

---

```bash
delaycompress
```

- **Don't compress the most recent** rotated file (`access.log.1`)
- Wait until next rotation to compress it
- This is because Nginx might still be writing to `.log.1` briefly after rotation

---

```bash
sharedscripts
```

- Run the `postrotate` script **only once** even if multiple log files matched `*.log`
- Without this, the script would run once per log file

---

## The Most Important Part — `postrotate`

```bash
postrotate
    /bin/kill -USR1 `cat /run/nginx.pid 2>/dev/null` 2>/dev/null || true
endscript
```

This runs **after** the log files are rotated. Breaking it down further:

```bash
cat /run/nginx.pid 2>/dev/null
```

- Reads the Nginx master PID from the pid file
- `2>/dev/null` — if the file doesn't exist, suppress the error

```bash
/bin/kill -USR1 `...`  2>/dev/null
```

- Sends SIGUSR1 to Nginx master → triggers log file reopen
- `2>/dev/null` — suppress any kill errors silently

```bash
|| true
```

- If the whole command fails (Nginx not running, no PID file), **don't let logrotate fail**
- Just return success and move on

---

## The Full Flow When Logrotate Runs

```
logrotate triggers (daily)
        ↓
access.log → renamed to access.log.1     (old file)
new empty access.log created             (with 0745 nginx root)
        ↓
postrotate script runs
        ↓
kill -USR1 → Nginx closes old fd → reopens access.log by name
        ↓
Nginx now writes to the new access.log ✓
        ↓
access.log.1 stays uncompressed (delaycompress)
access.log.2+ get compressed as .gz
after 10 rotations, oldest file is deleted
```

---

## Why `2>/dev/null || true` is Good Practice

Without it, if Nginx is stopped/restarting when logrotate runs, the whole rotation job would **fail and throw alerts**. The `|| true` makes the postrotate step **always succeed** — a common defensive pattern in logrotate configs.

----------------
------

From a **Linux system perspective** — treating Tomcat as any other daemon writing to files:

---

## 1. **Log Rotation: `logrotate`** (system-level, not app-level)

Edit `/etc/logrotate.d/tomcat` (or create it):

```
/opt/tomcat/logs/*.log /opt/tomcat/logs/catalina.out {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    copytruncate  # critical: allows Tomcat to keep writing without restart
    sharedscripts
    postrotate
        # Optional: send signal to Tomcat to reopen logs if not using copytruncate
        # systemctl kill -s HUP tomcat.service 2>/dev/null || true
    endscript
}
```

**Why `copytruncate`?** Tomcat keeps file handles open; truncating in-place breaks logging. `copytruncate` copies then truncates original, keeping FD valid.

---

## 2. **Disable/Redirect `catalina.out`**

`catalina.out` is unbounded by default. Two approaches:

**A) Redirect it to `/dev/null` in systemd service** (if using systemd):
```ini
# /etc/systemd/system/tomcat.service.d/override.conf
[Service]
StandardOutput=null
StandardError=null
```

**B) Rotate it like other logs** (with `copytruncate` as above)

---

## 3. **Disk Space Guardrails**

**a) Set up disk usage monitoring** (cron + alert):
```bash
#!/bin/bash
# /usr/local/bin/check-tomcat-logs.sh
THRESHOLD=$((10*1024*1024*1024))  # 10GB
CURRENT=$(du -sb /opt/tomcat/logs | cut -f1)
if [ $CURRENT -gt $THRESHOLD ]; then
    logger -t tomcat-logs "Log dir size ${CURRENT} exceeds ${THRESHOLD}"
    # Or send email/alert
fi
```

Add to crontab: `0 * * * * /usr/local/bin/check-tomcat-logs.sh`

**b) Filesystem quotas** (optional, overkill for single service)

---

## 4. **Separate Log Filesystem** (if log volume is high)

Mount a dedicated disk/partition or LVM volume for `/opt/tomcat/logs`:
```bash
# /etc/fstab
/dev/vdb1 /opt/tomcat/logs ext4 defaults,noatime 0 2
```

Benefits:
- Isolate logs from app disks
- Easier to expand/backup
- Can set different mount options (e.g., `nodiratime`)

---

## 5. **Access Logs** (Tomcat built-in)

Enable `AccessLogValve` in `server.xml` — it writes separate files per day:
```xml
<Valve className="org.apache.catalina.valves.AccessLogValve"
       directory="logs"
       prefix="access_log"
       suffix=".log"
       pattern="%h %l %u %t &quot;%r&quot; %s %b"
       rotatable="true" />
```

Rotate these with `logrotate` as well (same config).

---

## 6. **Permissions & Ownership**

Ensure correct ownership:
```bash
chown -R tomcat:tomcat /opt/tomcat/logs
chmod 750 /opt/tomcat/logs
```

Log files should be `640` (readable by admins, not world-readable if sensitive).

---

## 7. **Systemd Service Tweaks** (if using systemd)

Create a drop-in to limit log output if Tomcat runs under systemd (which captures stdout/stderr to journal):

```ini
# /etc/systemd/system/tomcat.service.d/limits.conf
[Service]
# Limit journal size (journald handles this)
# But redirect Tomcat's own stdout/stderr to files, not journal
StandardOutput=file:/opt/tomcat/logs/tomcat.stdout
StandardError=file:/opt/tomcat/logs/tomcat.stderr
```

Then rotate those files with `logrotate` too.

---

## 8. **Compression Offload**

If logs are huge, compress rotated ones with higher compression:
```bash
# In logrotate config, use:
compress
compresscmd /usr/bin/xz   # instead of gzip, better ratio
compressext .xz
```

Trade-off: CPU vs disk space.

---

## 9. **Automated Cleanup of Old Archives**

If you keep compressed logs for auditing, move them to cheaper storage:

```bash
# In logrotate postrotate:
find /opt/tomcat/logs -name "*.log.*.gz" -mtime +90 -delete
# Or move to S3/backup storage with rclone
```

---

## 10. **Monitoring & Alerting** (system-level)

Use existing monitoring stack (Prometheus node exporter, Netdata, etc.) to track:
- `/opt/tomcat/logs` disk usage
- Log file growth rate (spikes indicate excess DEBUG or runaway loops)
- Number of rotated files (stuck rotation?)

---

## Summary: The "Linux Sysadmin" Approach

| Task | Tool |
|------|------|
| Rotation | `logrotate` (copytruncate) |
| Disk guardrails | cron script + df alerts |
| Permissions | chown/chmod, no world-readable |
| Redundancy | Separate mount or LVM |
| Compress | `xz` or `gzip` |
| Access logs | Tomcat's AccessLogValve + rotation |
| Systemd | Redirect stdout/stderr to files |
| Retention | Agressively prune (>30d for UAT, 90d for prod) |

**Key principle:** Logs are ephemeral in UAT. Rotate daily or by size (100–500MB), keep 14–30 days, compress aggressively. Ship to central if needed, but that's beyond "Linux system perspective."

Want a ready-to-deploy `logrotate` config and monitoring script?
