# Troubleshoot GVM

> 1. Update Kali Linux with `sudo apt update`.
>     
> 2. Install Greenbone Community Edition with `sudo apt install gvm`.
>     
> 3. Configure Greenbone Community Edition with `sudo gvm-setup` and note the provided _admin_ password from the output
>     
> 4. Check the install status with `gvm-check-setup`.
>     
> 5. Visit [https://127.0.0.1:9392](https://127.0.0.1:9392) and log in using the credentials output in step 3.
>     
> 6. Verify the feed status before starting your first scan.

# Troubleshoot GVM 

Below is a **complete, step‑by‑step checklist** that will:

1. **Stop and delete every OpenVAS / GVM component** (packages, binaries, config files, runtime dirs, system‑d units, PostgreSQL DB, users, feeds, logs, …).  
2. **Re‑install everything from scratch** and run the official *setup* script so you end up with a brand‑new, clean installation.

> **⚠️ WARNING** – All scan results, credentials, custom NVTs, certificates, and any other data stored by Greenbone Vulnerability Manager (GVMD) will be **permanently lost**. Make a backup first if you need anything later.

The commands are written for a **Debian‑/Ubuntu‑based distro** (Kali, Debian, Ubuntu, Pop!_OS, …).  
If you are on an RPM‑based system (CentOS / Rocky / AlmaLinux / Fedora) see the *RPM‑based quick‑reference* at the end.

---

## 1️⃣ STOP ALL RELATED SERVICES

```bash
# Stop the services that belong to the GVM suite
sudo systemctl stop gvmd.service
sudo systemctl stop ospd-openvas.service
sudo systemctl stop gsad.service      # the web UI (sometimes called gsa.service)
sudo systemctl stop notus-scanner.service   # optional, may not be installed
sudo systemctl stop gsa.service        # legacy name, some installations still have it
```

> If any of those services are not found, ignore the error – they simply aren’t installed.

---

## 2️⃣ UNINSTALL PACKAGES (PURGE)

The meta‑package that pulls everything together on Kali/Ubuntu is `gvm`.  
It depends on `gvmd`, `gsa`/`gsad`, `openvas-scanner`, `ospd-openvas`, `greenbone-nvt-sync`, `greenbone-scap-data`, etc.

```bash
# Purge everything that belongs to the GVM suite
sudo apt-get purge -y \
    gvm \
    gvmd \
    gsa \
    gsad \
    openvas-scanner \
    ospd-openvas \
    greenbone-nvt-sync \
    greenbone-scap-data \
    greenbone-certdata \
    greenbone-feed-sync \
    python3-gvm \
    python3-gvm-tools \
    notus-scanner \
    notus-data

# Remove any stray packages that were installed as dependencies
sudo apt-get autoremove -y --purge
sudo apt-get autoclean
```

> `apt-get purge` removes both the binaries *and* the configuration files that live under `/etc/`.  
> `autoremove` clears libraries that were pulled in only for GVM and are no longer needed.

---

## 3️⃣ ERASE ALL DATA & CONFIGURATION THAT REMAIN

Even after a purge, a handful of directories and database objects survive because they are **outside** the package’s control (runtime files, PostgreSQL data, system users).

### 3.1 System users / groups created by the packages

```bash
# The default system user is `_gvm`.  Some setups use `gvm` – delete both just in case.
sudo deluser --remove-home _gvm   || true
sudo deluser --remove-home gvm    || true
sudo delgroup _gvm                || true
sudo delgroup gvm                 || true
```

### 3.2 Runtime / PID / lock files in `/run` (tmpfs) and `/var/run`

```bash
sudo rm -rf /run/gvmd
sudo rm -rf /run/ospd-openvas
sudo rm -rf /run/gsad
sudo rm -rf /var/run/gvmd
sudo rm -rf /var/run/ospd-openvas
sudo rm -rf /var/run/gsad
```

### 3.3 Persistent data directories

```bash
# Main GVM data tree – removes NVTs, SCAP, Cert data, DB lock files, logs, etc.
sudo rm -rf /var/lib/gvm
sudo rm -rf /var/lib/openvas      # older name, may still be there
sudo rm -rf /var/log/gvm
sudo rm -rf /var/log/openvas
sudo rm -rf /var/cache/gvm
sudo rm -rf /etc/gvm
sudo rm -rf /etc/openvas
sudo rm -rf /usr/local/var/lib/openvas   # if you ever compiled from source
sudo rm -rf /usr/local/etc/openvas
```

### 3.4 PostgreSQL – drop the GVMD database and role

> **Only perform these actions if you are 100 % sure that the PostgreSQL cluster on this host is *used only* for GVM*.  
> If you have other databases you must **not** drop the whole cluster.

```bash
# Stop PostgreSQL so we can safely delete the DB files (optional but clean)
sudo systemctl stop postgresql

# Drop the GVM database and role (if they exist)
sudo -u postgres psql <<'EOF'
\c postgres
DROP DATABASE IF EXISTS gvmd;
DROP ROLE IF EXISTS _gvm;
DROP ROLE IF EXISTS gvm;   -- just in case
\q
EOF

# If you want to wipe the *entire* PostgreSQL data directory (dangerous!):
# sudo rm -rf /var/lib/postgresql/   # <-- ONLY if you have no other DBs
```

### 3.5 Clean up any lingering systemd unit overrides

```bash
sudo rm -rf /etc/systemd/system/gvmd.service.d
sudo rm -rf /etc/systemd/system/ospd-openvas.service.d
sudo rm -rf /etc/systemd/system/gsad.service.d
sudo rm -rf /etc/systemd/system/notus-scanner.service.d
```

### 3.6 Reload systemd to forget the deleted units

```bash
sudo systemctl daemon-reload
```

At this point **everything** that belongs to the old OpenVAS / GVM installation is gone – there are no binaries, no config files, no runtime files, and no database.

---

## 4️⃣ RE‑INSTALL THE GVM STACK FROM SCRATCH

You can now install a *clean* version of the Greenbone Vulnerability Manager.  
The easiest way on Kali/Ubuntu is to let the distribution’s packages do all the heavy lifting.

```bash
# Update repo metadata
sudo apt-get update

# Install the meta‑package that pulls in everything you need
sudo apt-get install -y gvm
```

The `gvm` package will install:

* `gvmd` – the manager daemon (the “backend”)
* `gsad` – Greenbone Security Assistant (web UI)
* `openvas-scanner` – the OpenVAS scanner engine (now called *ospd-openvas* + *openvas*)
* `ospd-openvas` – bridging daemon
* `greenbone-feed-sync` (or `greenbone-nvt-sync`) – pulls the NVT/SCAP/CERT feeds
* Supporting libraries, Python bindings, etc.

### 4.1 Initialise the PostgreSQL cluster (if it isn’t already)

Debian/Ubuntu automatically creates a default PostgreSQL cluster (e.g. version 15).  
If you stopped it earlier, start it again:

```bash
sudo systemctl enable --now postgresql
```

Create the database, role and initialise the schema:

```bash
# Create a PostgreSQL role that GVM will use (named _gvm)
sudo -u postgres createuser -DRS -P _gvm   # you’ll be prompted for a password.
# (You can keep the password simple – it is stored in /etc/gvm/pg_gvm.conf)

# Create the GVMD database owned by that role
sudo -u postgres createdb -O _gvm gvmd
```

> The `gvm-setup` script (run later) will automatically create the role and DB if they don’t exist, but doing it manually now avoids extra prompts.

### 4.2 Run the official *setup* script

The package ships a helper that does **all** of the following in the right order:

* Generates the GVM system user (`_gvm`) if missing.
* Generates TLS certificates for the scanner and for the web UI.
* Imports the NVT/SCAP/CERT feeds (this can take a while – ~15‑30 min depending on your connection).
* Creates an admin user (`admin`) with password `admin` (you should change it later).
* Starts and enables the required systemd services.

```bash
# Run the installer – it will ask you a few yes/no questions.
sudo gvm-setup
```

You should see a long output similar to:

```
[+] Installing GVM data files
[+] Creating GVM system user '_gvm'
[+] Creating database 'gvmd' owned by '_gvm'
[+] Running database migrations ...
[+] Creating admin user "admin" (password "admin")
[+] Starting all GVM services
[+] All checks passed
```

If any step fails, the script will print a helpful error message.  
Common problems:

| Failure | Why | Fix |
|---------|------|-----|
| `FATAL: role "_gvm" does not exist` | PostgreSQL role missing or password mismatch | Ensure `_gvm` role exists and that `/etc/gvm/pg_gvm.conf` contains the correct password |
| `cannot connect to redis` | Redis not installed or not running (required for some components) | `sudo apt-get install -y redis-server && sudo systemctl enable --now redis-server` |
| `feed sync failed` | No internet / firewall block | Ensure the host can reach `download.greenbone.org` on ports 443/80 |

When `gvm-setup` finishes, it will also **enable** the services:

```bash
sudo systemctl is-enabled gvmd
sudo systemctl is-enabled ospd-openvas
sudo systemctl is-enabled gsad   # or gsa
```

All should be `enabled`. If not, enable them manually:

```bash
sudo systemctl enable gvmd ospd-openvas gsad
```

### 4.3 Verify everything is running

```bash
# Systemd status
sudo systemctl status gvmd
sudo systemctl status ospd-openvas
sudo systemctl status gsad

# Quick journal tail (look for “listening on …”)
sudo journalctl -u gvmd -n 15
sudo journalctl -u ospd-openvas -n 15
sudo journalctl -u gsad -n 15
```

Typical “good” lines:

```
gvmd[12345]: INFO  gvmd[12345]: listening on 0.0.0.0:9390 (IPv4)
ospd-openvas[12346]: INFO  ospd-openvas[12346]: OSPD listening on /run/ospd-openvas/ospd.sock
gsad[12347]: INFO  gsad[12347]: Listening on 0.0.0.0:9390 (HTTPS)
```

### 4.4 Test the web UI

Open a browser on the same machine (or tunnel with `ssh -L 9390:localhost:9390 user@host`) and go to:

```
https://<your‑IP-or‑hostname>:9390/
```

You’ll get a warning about a self‑signed certificate – accept it.

Login with the credentials you created (default from `gvm-setup` is **admin / admin**, but you should change the password immediately):

```bash
# Change password for admin
sudo runuser -u _gvm -- gvmd --modify-user=admin --new-password='<your-password>'
```

### 4.5 (Optional) Re‑sync the feed manually

If you want to double‑check the feed or refresh it later:

```bash
# NVT feed (default)
sudo -u _gvm greenbone-nvt-sync

# SCAP data
sudo -u _gvm greenbone-scap-sync

# CERT data
sudo -u _gvm greenbone-certdata-sync
```

---

## 5️⃣ QUICK‑REFERENCE SCRIPT (Copy‑Paste)

> **Run this **as a single block** only if you really want to *nuke* the current installation and start over.  
> It will stop services, purge packages, delete all data, reinstall, and run the setup wizard.  
> You’ll be prompted for the PostgreSQL password for the `_gvm` role during creation.

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "=== STEP 1: stop all GVM services ==="
sudo systemctl stop gvmd.service ospd-openvas.service gsad.service gsa.service notus-scanner.service || true

echo "=== STEP 2: purge packages ==="
sudo apt-get purge -y \
    gvm gvmd gsa gsad openvas-scanner ospd-openvas \
    greenbone-nvt-sync greenbone-scap-data greenbone-certdata \
    greenbone-feed-sync python3-gvm python3-gvm-tools notus-scanner notus-data
sudo apt-get autoremove -y --purge
sudo apt-get autoclean

echo "=== STEP 3: delete system users & groups ==="
sudo deluser --remove-home _gvm || true
sudo deluser --remove-home gvm  || true
sudo delgroup _gvm || true
sudo delgroup gvm  || true

echo "=== STEP 4: erase runtime & persistent files ==="
sudo rm -rf /run/gvmd /run/ospd-openvas /run/gsad /var/run/gvmd /var/run/ospd-openvas /var/run/gsad
sudo rm -rf /var/lib/gvm /var/lib/openvas /var/log/gvm /var/log/openvas /var/cache/gvm /etc/gvm /etc/openvas
sudo rm -rf /usr/local/var/lib/openvas /usr/local/etc/openvas

echo "=== STEP 5: drop PostgreSQL database & role ==="
sudo systemctl stop postgresql || true
sudo -u postgres psql <<'EOF'
DROP DATABASE IF EXISTS gvmd;
DROP ROLE IF EXISTS _gvm;
DROP ROLE IF EXISTS gvm;
EOF

echo "=== STEP 6: reload systemd ==="
sudo systemctl daemon-reload

echo "=== STEP 7: reinstall GVM meta‑package ==="
sudo apt-get update
sudo apt-get install -y gvm

echo "=== STEP 8: create PostgreSQL role & database (you'll be asked for a password) ==="
sudo -u postgres createuser -DRS -P _gvm
sudo -u postgres createdb -O _gvm gvmd

echo "=== STEP 9: run the official setup wizard ==="
sudo gvm-setup

echo "=== DONE! ==="
echo "You can now access the web UI at https://<your‑IP>:9390"
echo "Default admin credentials are admin / admin (change them ASAP)."
```

Save it as `reset-gvm.sh`, make it executable (`chmod +x reset-gvm.sh`) and run `./reset-gvm.sh`.  
The script will stop at each `sudo` prompt if it needs a password.

---

## 6️⃣ RPM‑Based Systems (CentOS 8 / Rocky 9 / AlmaLinux 9 / Fedora)

If you are on an RPM‑based distro, the *concept* is identical; the package names differ:

| Debian/Ubuntu name | RPM name |
|--------------------|----------|
| `gvm` (meta)      | `greenbone-gvm` |
| `gvmd`            | `gvmd` |
| `gsad`            | `gsad` |
| `openvas-scanner` | `openvas-scanner` |
| `ospd-openvas`    | `ospd-openvas` |
| `greenbone-nvt-sync` | `greenbone-nvt-sync` |

### 6.1 Remove everything

```bash
sudo dnf remove -y greenbone-gvm gvmd gsad openvas-scanner ospd-openvas \
                greenbone-nvt-sync greenbone-scap-data greenbone-certdata \
                python3-gvm notus-scanner
sudo dnf autoremove -y
```

### 6.2 Delete data & users

```bash
# System account (normally `gvm` on RPM)
sudo userdel -r -f gvm   || true
sudo groupdel gvm        || true

# Runtime / persistent dirs
sudo rm -rf /var/lib/gvm /var/log/gvm /etc/gvm /run/gvmd /run/ospd-openvas /run/gsad

# PostgreSQL (if you only use it for GVM)
sudo systemctl stop postgresql
sudo -u postgres psql <<'EOF'
DROP DATABASE IF EXISTS gvmd;
DROP ROLE IF EXISTS gvm;
EOF
```

### 6.3 Re‑install

```bash
sudo dnf install -y greenbone-gvm
sudo gvm-setup   # same script works on RPM too
```

### 6.4 Enable & start services

```bash
sudo systemctl enable --now gvmd ospd-openvas gsad
```

The rest of the verification (web UI, admin login) is identical.

---

## 7️⃣ TL;DR Checklist (What to copy/paste)

```bash
# 1) Stop services
sudo systemctl stop gvmd ospd-openvas gsad gsa notus-scanner || true

# 2) Purge packages (Debian/Ubuntu)
sudo apt-get purge -y gvm gvmd gsa gsad openvas-scanner ospd-openvas \
    greenbone-nvt-sync greenbone-scap-data greenbone-certdata \
    python3-gvm python3-gvm-tools notus-scanner notus-data
sudo apt-get autoremove -y --purge
sudo apt-get autoclean

# 3) Delete system accounts
sudo deluser --remove-home _gvm || true
sudo deluser --remove-home gvm  || true
sudo delgroup _gvm || true
sudo delgroup gvm  || true

# 4) Remove runtime & data dirs
sudo rm -rf /run/gvmd /run/ospd-openvas /run/gsad /var/run/gvmd /var/run/ospd-openvas /var/run/gsad
sudo rm -rf /var/lib/gvm /var/lib/openvas /var/log/gvm /var/log/openvas /var/cache/gvm /etc/gvm /etc/openvas

# 5) Drop PostgreSQL DB and role (if you have no other DBs)
sudo systemctl stop postgresql || true
sudo -u postgres psql <<'EOF'
DROP DATABASE IF EXISTS gvmd;
DROP ROLE IF EXISTS _gvm;
DROP ROLE IF EXISTS gvm;
EOF

# 6) Reload systemd
sudo systemctl daemon-reload

# 7) Reinstall from repo
sudo apt-get update
sudo apt-get install -y gvm

# 8) Create PostgreSQL role+db (optional – gvm-setup does it automatically)
sudo -u postgres createuser -DRS -P _gvm   # set a password when prompted
sudo -u postgres createdb -O _gvm gvmd

# 9) Run the setup wizard (this will fill the DB, sync feeds, create admin)
sudo gvm-setup

# 10) Verify
sudo systemctl status gvmd ospd-openvas gsad
sudo journalctl -u gvmd -n 10
```

After step 9 you should be able to open `https://<your‑host>:9390/` and log in with the admin account you created.

---

## 8️⃣ Common Pitfalls & How to Diagnose Them

| Problem | Symptom | How to fix |
|---------|---------|------------|
| **GVMD fails to start because the DB role/password mismatches** | `FATAL: password authentication failed for user "_gvm"` in `journalctl -u gvmd` | Edit `/etc/gvm/pg_gvm.conf` (or `/etc/default/gvmd`) to contain the exact password you set when you created the `_gvm` role, then restart `gvmd`. |
| **Feed sync hangs / fails** | `greenbone-nvt-sync` never finishes, logs show *connection timed out* | Check internet connectivity, DNS, firewall (port 443 to `download.greenbone.org`). Try `curl -I https://download.greenbone.org` to verify. |
| **PID file still missing after reinstall** | Same timeout error as before, even after purge | Ensure the systemd unit override (RuntimeDirectory) exists or the manual `/run/gvmd` dir is created; check file permissions (`stat /run/gvmd`). |
| **PostgreSQL refuses to start** | `systemctl status postgresql` shows errors like “data directory missing” | If you dropped the whole cluster, recreate it: `sudo pg_createcluster 15 main --start` (replace version). Then re‑create the role and DB. |
| **Web UI gives 502 Bad Gateway** | `gsad` is not listening on port 9390 | `sudo systemctl restart gsad` and check `journalctl -u gsad`. May need to regenerate certificates: `sudo -u _gvm gvm-manage-certs -a` then restart. |
| **Old binaries still linger** | `which gvmd` points to `/usr/local/bin/gvmd` after purge | Remove any manually compiled leftovers: `sudo rm -f /usr/local/bin/gvmd /usr/local/sbin/gvmd /usr/local/libexec/openvas/*`. |

---

## 9️⃣ TL;DR One‑liner (if you absolutely trust the script)

```bash
sudo systemctl stop gvmd ospd-openvas gsad || true && \
sudo apt-get purge -y gvm gvmd gsa gsad openvas-scanner ospd-openvas greenbone-nvt-sync greenbone-scap-data greenbone-certdata python3-gvm python3-gvm-tools notus-scanner notus-data && \
sudo apt-get autoremove -y --purge && sudo apt-get autoclean && \
sudo deluser --remove-home _gvm || true && sudo delgroup _gvm || true && \
sudo rm -rf /run/gvmd /run/ospd-openvas /run/gsad /var/run/gvmd /var/run/ospd-openvas /var/run/gsad && \
sudo rm -rf /var/lib/gvm /var/lib/openvas /var/log/gvm /var/log/openvas /var/cache/gvm /etc/gvm /etc/openvas && \
sudo systemctl stop postgresql || true && \
sudo -u postgres psql -c "DROP DATABASE IF EXISTS gvmd; DROP ROLE IF EXISTS _gvm;" && \
sudo systemctl daemon-reload && \
sudo apt-get update && sudo apt-get install -y gvm && \
sudo -u postgres createuser -DRS -P _gvm && sudo -u postgres createdb -O _gvm gvmd && \
sudo gvm-setup
```

**Run that line only if you really want to *completely* wipe the current installation** – it will delete everything listed above and then reinstall a fresh copy.

---

### 🎉 You’re all set!

You now have a **clean slate**: no left‑over configuration, no stale PID files, a fresh PostgreSQL database, and a brand‑new set of vulnerability‑assessment feeds.  
Launch the web UI, change the admin password, and start scanning again.

If you hit any snag, copy the exact **journalctl** output for the failing service (`gvmd`, `ospd-openvas`, or `gsad`) and let me know – the logs will point straight to the remaining issue. Happy hacking (responsibly)! 🚀

# Trobuleshoot space utilized by postgresql 

Below is a **complete “what‑to‑do when you run out of disk on the / partition”** for a Greenbone Vulnerability Manager (a.k.a. OpenVAS) installation.  
It shows you how to verify that PostgreSQL is the offender, how to free the space safely, and how to prevent the problem from coming back.

---

## 1️⃣ Quick‐look: What is really eating space?

```bash
# 1️⃣ Overall usage of the root filesystem
df -h /

# 2️⃣ Where are the biggest directories on / ?
sudo du -h --max-depth=2 / | sort -hr | head -20

# 3️⃣ PostgreSQL data directory (default on Debian/Ubuntu)
sudo du -h --max-depth=2 /var/lib/postgresql | sort -hr | head -20
```

Typical results on a 25 GB disk look like this when gvmd has been used for a while:

```
/var/lib/postgresql          12G  <-- tables (reports, results, tasks, …)
 /var/lib/postgresql/15/main 12G
/var/lib/gvm                 3.2G <-- NVT/SCAP/CERT feeds, private certs, logs
/var/log                    1.1G <-- gsad/gvmd logs, journald may be larger
```

If the **/var/lib/postgresql** tree is the biggest chunk (≥ 10 GB), you have already stored a lot of scan data in the GVMD database.

---

## 2️⃣ Verify *which* tables are huge

Launch `psql` as the GVMD DB role (`_gvm` on Debian/Ubuntu, `gvm` on RPMs).  
If you are not sure of the role name, check `/etc/gvm/pg_gvm.conf`.

```bash
# On Debian/Ubuntu (default role is _gvm)
sudo -u _gvm psql -d gvmd -c "
SELECT
    schemaname,
    relname,
    pg_total_relation_size(relid) AS total_bytes,
    pg_size_pretty(pg_total_relation_size(relid)) AS total_pretty
FROM pg_catalog.pg_statio_user_tables
ORDER BY total_bytes DESC
LIMIT 20;
"
```

You will usually see three tables that dominate the size:

| Table (schema) | What it stores | Typical size when you have many scans |
|----------------|----------------|--------------------------------------|
| `public.reports` | Full XML report for each finished scan | 150 – 300 KB per report |
| `public.results` | Individual CVE results (one row per finding) | 1 – 3 KB per result |
| `public.tasks`   | Scan jobs (metadata, schedule) | tiny, but a task is kept forever unless you delete it |

If those three tables together make up > 80 % of the DB, you have a **retention problem**.

---

## 3️⃣ Safely prune old scan data

> **⚠️ IMPORTANT** – Always **back up** the database *before* mass delete operations.  
> A cheap way is a dump of just the tables you’re about to truncate:

```bash
# Create a compressed backup in /root (or any other safe location)
sudo -u _gvm pg_dump -Fc -t reports -t results -t tasks gvmd > /root/gvmd_pre_prune.dump
```

### 3.1 Delete by age (recommended)

GVMD ships a built‑in CLI that can delete tasks, reports and results by ID.  
You can combine it with a small SQL snippet that picks *old* rows.

**Step A – Get IDs older than X days (e.g. 30 days):**

```bash
# Replace 30 with the number of days you consider “old”
sudo -u _gvm psql -d gvmd -t -A -c "
SELECT task.id
FROM task
WHERE task.modify_time < now() - interval '30 days';
" > /tmp/old_task_ids.txt
```

**Step B – Delete them with gvmd:**

```bash
while IFS= read -r TASK_ID; do
    sudo -u _gvm gvmd --delete-task="$TASK_ID"
done < /tmp/old_task_ids.txt
```

`gvmd --delete-task` automatically removes the corresponding reports, results and notes, and it also runs a `VACUUM` on the affected tables.

**If you only want to delete reports (keeping the task objects):**

```bash
sudo -u _gvm psql -d gvmd -t -A -c "
SELECT report.id
FROM report
WHERE report.creation_time < now() - interval '30 days';
" | while read REPORT_ID; do
    sudo -u _gvm gvmd --delete-report="$REPORT_ID"
done
```

### 3.2 One‑shot “truncate everything” (use only on a test or when you really want a clean slate)

```bash
sudo -u _gvm psql -d gvmd <<'EOF'
TRUNCATE TABLE report CASCADE;
TRUNCATE TABLE result CASCADE;
TRUNCATE TABLE task CASCADE;
TRUNCATE TABLE note CASCADE;
TRUNCATE TABLE host CASCADE;
TRUNCATE TABLE port CASCADE;
EOF
```

> **Note** – `CASCADE` removes dependent rows (e.g. results that belong to a report).  
> After a truncate you should also run `VACUUM FULL` (see § 5).

---

## 4️⃣ Reclaim the freed space inside PostgreSQL

When rows are deleted PostgreSQL only marks the space as reusable; it does **not** return it to the OS automatically.  
Run a manual vacuum (or a full vacuum if you truly want to shrink the data files).

```bash
# Normal vacuum – quick, does not lock long‑running queries
sudo -u _gvm vacuumdb -d gvmd -v

# Aggressive vacuum – re‑writes the whole table, requires extra free space
sudo -u _gvm vacuumdb -d gvmd --full --verbose
```

If after a full vacuum the `pg_total_relation_size` numbers are still huge, you may have bloated `pg_wal` (write‑ahead‑log) files.

---

## 5️⃣ Trim the WAL / checkpoints (PostgreSQL side)

The WAL can temporarily swell if you ran a massive delete or a feed sync.  
You can safely shrink it by forcing a checkpoint and then removing old WAL files.

```bash
# Force a checkpoint (requires superuser)
sudo -u postgres psql -c "CHECKPOINT;"

# Verify current WAL usage
sudo -u postgres psql -c "SELECT * FROM pg_ls_waldir();"

# If you see many *.partial or old *.wal files you can delete them
# (only when the server is idle and after the checkpoint)
sudo find /var/lib/postgresql/15/main/pg_wal -type f -name '0*' -delete
```

### 5.1 Optional: make WAL lighter forever

Edit `/etc/postgresql/15/main/postgresql.conf` (adjust version number if needed):

```conf
# Reduce the default maximum size of the WAL (default 1 GB)
max_wal_size = 512MB
# Keep checkpoints more frequent (default 5 min)
checkpoint_timeout = 5min
# Enable on‑the‑fly compression (PostgreSQL 13+)
wal_compression = on
```

Then restart PostgreSQL:

```bash
sudo systemctl restart postgresql
```

---

## 6️⃣ Clean up *non‑database* GVM data

### 6.1 NVT/SCAP/CERT feeds

The feeds are large but static (≈ 2 GB total). If you keep them on the same 25 GB root partition, they will **temporarily double** during a sync because the download is first unpacked, then the old feed is removed.

**Solution A – Move the feed to another mount point**

```bash
# 1️⃣ Create a new mount (e.g. /data/gvm) – adjust to your environment
sudo mkdir -p /data/gvm
# If you have a spare disk or LVM volume:
#   sudo mkfs.ext4 /dev/sdxY
#   sudo mount /dev/sdxY /data/gvm
#   add the line to /etc/fstab for persistence.

# 2️⃣ Stop GVM services
sudo systemctl stop gvmd ospd-openvas gsad

# 3️⃣ Move the existing feed
sudo rsync -a /var/lib/gvm/ /data/gvm/
# Verify the copy succeeded, then rename the original (just in case)
sudo mv /var/lib/gvm /var/lib/gvm.bak

# 4️⃣ Symlink the new location
sudo ln -s /data/gvm /var/lib/gvm

# 5️⃣ Ensure correct ownership
sudo chown -R _gvm:_gvm /data/gvm

# 6️⃣ Restart services
sudo systemctl start gvmd ospd-openvas gsad
```

Now the feed will live on a partition with plenty of space, and future `greenbone-nvt-sync` runs won’t fill `/`.

### 6.2 Log files

Both **systemd‑journal** and the GVM log files (`/var/log/gvm/*.log`) can grow unchecked.

```bash
# Limit systemd‑journal to 500 M (adjust as you like)
sudo sed -i 's/^#SystemMaxUse=.*/SystemMaxUse=500M/' /etc/systemd/journald.conf
sudo systemctl restart systemd-journald

# Rotate GVM logs daily and keep 7 days (create /etc/logrotate.d/gvm)
cat <<'EOF' | sudo tee /etc/logrotate.d/gvm
/var/log/gvm/*.log {
    daily
    missingok
    rotate 7
    compress
    delaycompress
    notifempty
    create 0640 _gvm _gvm
    sharedscripts
    postrotate
        systemctl reload gvmd >/dev/null 2>&1 || true
    endscript
}
EOF
```

### 6.3 Temporary files created by feed sync

`greenbone-nvt-sync` first downloads a **compressed** tarball (~2 GB) and then expands it (≈ 6 GB temporary).  
If you ever see errors like *“no space left on device”* while syncing, you can force the sync to use a different temp directory:

```bash
export TMPDIR=/data/tmp   # a directory on the big filesystem
mkdir -p $TMPDIR
sudo -u _gvm greenbone-nvt-sync
```

---

## 7️⃣ Moving the **PostgreSQL data directory** (the heavy‑hitter)

If the database itself (not just the feed) needs more room, moving the whole PostgreSQL cluster to a bigger partition is the cleanest solution.

### 7.1 Prepare a new mount point

```bash
sudo mkdir -p /data/pg
# e.g. mount a new disk or LVM volume:
# sudo mkfs.ext4 /dev/sdxY
# sudo mount /dev/sdxY /data/pg
# add to /etc/fstab for persistence
```

### 7.2 Stop PostgreSQL and copy the data

```bash
sudo systemctl stop postgresql
sudo rsync -a /var/lib/postgresql/ /data/pg/
# Double‑check the copy succeeded
sudo diff -r /var/lib/postgresql/ /data/pg/ && echo "Copy OK"
```

### 7.3 Tell PostgreSQL where the data are

Edit `/etc/postgresql/15/main/postgresql.conf` (replace *15* with your version) and set:

```conf
data_directory = '/data/pg/15/main'
```

Or you can add a **systemd override** to avoid editing the file:

```bash
sudo systemctl edit postgresql
# Add the following lines:
[Service]
Environment=PGDATA=/data/pg/15/main
```

### 7.4 Adjust ownership / permissions

```bash
sudo chown -R postgres:postgres /data/pg
```

### 7.5 Start PostgreSQL and verify

```bash
sudo systemctl daemon-reload
sudo systemctl start postgresql
sudo systemctl status postgresql
# Quick sanity check:
sudo -u postgres psql -c "\l"
```

If the DB comes up cleanly, you can now delete the old directory to free space:

```bash
sudo rm -rf /var/lib/postgresql
```

---

## 8️⃣ Automate House‑keeping (so you never run out again)

Add a **cron job** (run as root) that deletes scans older than *N* days and vacuums the DB:

```bash
# Edit root’s crontab
sudo crontab -e
```

```cron
# Delete GVM tasks older than 30 days – run daily at 02:30
30 2 * * * /usr/bin/bash -c '\
    ids=$(sudo -u _gvm psql -d gvmd -t -A -c "\
        SELECT id FROM task WHERE modify_time < now() - interval '\''30 days'\'';"); \
    for i in $ids; do sudo -u _gvm gvmd --delete-task=$i; done \
    && sudo -u _gvm vacuumdb -d gvmd --full --verbose'

# Rotate GVM logs (the logrotate config above will handle it automatically)
```

Feel free to adjust the `30 days` value to suit your retention policy.

---

## 9️⃣ Summary Checklist

| ✅ | Action | Why / What it does |
|----|--------|--------------------|
| 1 | `df -h /` & `du -sh /var/lib/postgresql` | Confirm you’re out of space because of PostgreSQL. |
| 2 | `psql` query of table sizes | Identify the biggest tables (`reports`, `results`, `tasks`). |
| 3 | Delete old tasks/reports via `gvmd --delete-task` (or `--delete-report`). | Frees DB rows. |
| 4 | `vacuumdb -d gvmd --full` | Returns freed space to the OS. |
| 5 | Trim `pg_wal` (`CHECKPOINT;` + remove old WAL files) | Removes leftover write‑ahead logs. |
| 6 | Clean GVM logs (`logrotate`, limit `systemd-journald`) | Keeps `/var/log` small. |
| 7 | Move NVT/SCAP/CERT feed to another mount (`/data/gvm`) | Prevents feed sync from blowing up `/`. |
| 8 | (Optional) Move PostgreSQL data directory to a larger volume | Gives the DB permanent head‑room. |
| 9 | Set up a cron job that prunes scans older than *X* days and vacuums | Guarantees you never hit the limit again. |
|10 | Verify after each step with `df -h` and `psql` size query | Ensure you actually reclaimed space. |

---

## 10️⃣ TL;DR One‑liner (if you *just* want to free space now)

```bash
# Delete all scans > 30 days, vacuum, and shrink WAL
sudo -u _gvm psql -d gvmd -t -A -c "
SELECT id FROM task WHERE modify_time < now() - interval '30 days';
" | while read T; do sudo -u _gvm gvmd --delete-task=$T; done

sudo -u _gvm vacuumdb -d gvmd --full --verbose
sudo -u postgres psql -c "CHECKPOINT;"
# Optional: delete old WAL files (only after checkpoint)
sudo find /var/lib/postgresql/15/main/pg_wal -type f -name '0*' -delete
```

Run `df -h /` again – you should see several gigabytes back.

---

### 🎯 Bottom line

- **Yes**, the PostgreSQL database that backs GVMD can easily consume **most of a 25 GB root partition** when you keep many scans.  
- **Freeing** that space is a two‑step process: **delete the old scan data** *via* `gvmd --delete-task` (or `--delete-report`) and then **vacuum** the database.  
- **Prevent recurrence** by moving the heavyweight directories (PostgreSQL data, NVT feed) to a larger mount and by scheduling regular prune‑and‑vacuum jobs.

If you need help with any specific step (e.g., moving PostgreSQL, creating the LVM/bind‑mount, or writing a prune script for your policy), just let me know! 🚀

-----
-----

# Greenbone Feed sycn troubleshoot

### Quick recap – what “SCAP, CERT, gvmd_data” actually are

| Feed | What it contains | Typical size (≈) |
|------|------------------|------------------|
| **SCAP** | OVAL definitions, XCCDF, CPE dictionaries – the “policy” side of the scanner | 150‑300 MiB (often a multi‑GB tarball after extracting) |
| **CERT** | CVE & security‑bulletin information from the CERT/CC feed | 100‑200 MiB (grows with each new CVE) |
| **gvmd_data** | Data that the GVMD daemon uses: port‑service info, exploit‑reference tables, advisory metadata, etc. | 30‑80 MiB (but a lot of small files) |

All three are pulled from the public Greenbone feed (the **feed** that powers OpenVAS/GVM).  The update process is essentially:

1. **Connect** to the feed server (usually via `rsync` on port 873 or HTTPS on 443).  
2. **Download** the incremental or full tarball.  
3. **Verify** the GPG signature (requires a correct system clock and the Greenbone public key).  
4. **Extract** the files into `/var/lib/openvas/feed/` (or `/var/lib/gvm/` on newer installations).  

Because each feed can be several hundred megabytes and because the extraction creates thousands of small files, the whole job can easily take **10‑30 minutes on a fast line** and **several hours on a slow or congested connection**.  

If you see the three feeds stuck in the **“update in progress”** state for an unusually long time, it usually comes down to one (or more) of the following reasons.

---

## 1. Network‑related bottlenecks

| Symptom | Why it happens | What to check |
|---------|----------------|----------------|
| **Very slow download** – the “in‑progress” bar barely moves | Low WAN bandwidth, high latency, or packet loss between your host and `feed.greenbone.net` | `ping -c5 feed.greenbone.net` – latency < 150 ms?<br>`traceroute feed.greenbone.net` – any long hops?<br>`speedtest-cli` or `wget -O‑ https://sync.greenbone.net` – actual throughput |
| **Stalled after a few MB** | A firewall or proxy is silently dropping large TCP streams (often on port 873 for rsync). | Verify that ports 443 (HTTPS) and 873 (rsync) are allowed outbound.<br>If you use an HTTP/HTTPS proxy, rsync won’t use it – you need to force HTTPS (`greenbone-feed-sync --type=all --mirror=https://download.greenbone.net`) |
| **Repeated reconnections** | The feed server is temporarily overloaded or you hit a rate‑limit. | Try a manual rsync: <br>```bash<br>rsync -avz --progress rsync://feed.greenbone.net:/feed/ /tmp/gvmd‑feed‑test/ <br>```<br>If it’s very slow, wait a few hours and try again. |

**Quick fix** – if your link is < 10 Mbps, consider scheduling the feed sync for off‑peak hours or limiting bandwidth:  

```bash
sudo -u gvm greenbone-feed-sync --type=all --rsync-options="--bwlimit=1024"
```  

(= 1 MiB/s ≈ 8 Mbit/s).

---

## 2. Disk I/O or space problems

| Symptom | Why it happens | What to check |
|---------|----------------|----------------|
| **“In progress” but no network traffic** | The download finished but the extraction is grinding on a slow disk (e.g., an old HDD, a virtual block device with heavy I/O contention). | `iostat -x 5 5` – look for high `%util` or long `await`.<br>`df -h` – ensure > 10 % free space on the feed partition. |
| **Extraction hangs** | The feed directory contains a stale lock file (`feed.lock`), so the extractor waits for a lock that never releases. | `ls -l /var/lib/gvm/feed.lock` (or `/var/lib/openvas/feed.lock`). If it’s old (> 10 min) and no `gvm-feed-sync` process is running, safely remove: `rm -f /var/lib/gvm/feed.lock`. |
| **Frequent “out‑of‑space” errors in the log** | The tarball is larger than the remaining space; extraction falls back to a half‑finished state. | `df -h /var/lib/gvm` – you need a few gigabytes free (≈ 5 GB for a full sync). |

**Quick fix** – If the disk is the bottleneck, temporarily move the feed directory to a faster volume and point GVM there:

```bash
sudo systemctl stop gvmd
sudo mv /var/lib/gvm /var/lib/gvm.bak
sudo mkdir /mnt/fastdisk/gvm
sudo rsync -a /var/lib/gvm.bak/ /mnt/fastdisk/gvm/
sudo ln -s /mnt/fastdisk/gvm /var/lib/gvm
sudo systemctl start gvmd
```

---

## 3. Concurrency / lock contention

The **three feeds** are actually **independent sync jobs**, but the GVM package ships a single `systemd` timer (`greenbone-feed-sync.service`) that runs them sequentially.  If for some reason multiple instances started (e.g., you launched `greenbone-nvt-sync`, `greenbone-scap-sync`, and `greenbone-certdata-sync` manually at the same time), they all try to acquire the same lock file and only one proceeds while the others sit idle, still reporting “in progress”.

**What to do**

```bash
# See live processes
ps -ef | grep -E 'greenbone.*sync' | grep -v grep
# Stop any stray processes
sudo pkill -f greenbone-.*sync
# Clean lock file (only if no sync is running!)
sudo rm -f /var/lib/gvm/feed.lock
# Restart the timer (or run manually)
sudo systemctl restart greenbone-feed-sync.service
```

Running them one‑by‑one also makes it easier to see where the slowdown occurs:

```bash
sudo -u gvm greenbone-nvt-sync      --verbose
sudo -u gvm greenbone-scap-sync     --verbose
sudo -u gvm greenbone-certdata-sync --verbose
sudo -u gvm greenbone-feed-sync     --verbose   # updates the rest (e.g. gvmd_data)
```

---

## 4. GPG verification / time‑skew

Before the files are extracted, `greenbone-feed-sync` verifies the **PGP signature** of each tarball.  If the system clock is far off, verification fails and the script retries every few minutes, appearing to be “stuck”.

**Check & fix**

```bash
timedatectl status               # ensure NTP is synchronized
sudo timedatectl set-ntp true   # enable NTP if not already
# Or force a sync:
sudo systemctl restart systemd-timesyncd
```

If you see messages like *“gpg: verification failed: No public key”* in `/var/log/gvm/gvmd.log`, import the current Greenbone public key:

```bash
wget -qO- https://www.greenbone.net/GBCommunitySigningKey.asc | sudo -u gvm gpg --import
```

---

## 5. Server‑side maintenance or backlog

The Greenbone feed servers occasionally run maintenance (e.g., rotating the rsync module) that can make the first sync after the maintenance very slow because **many incremental updates have piled up**.  If you have not performed a feed update for a week or more, the script will download a large “delta” plus the full NVT/SCAP data, which can easily take > 1 hour even on a decent line.

**What to do**

- **Patience** – let it finish.  In most cases it will eventually complete.
- **Manual “full” sync** – if you suspect the incremental chain is broken, force a full re‑download:

```bash
sudo -u gvm greenbone-feed-sync --type=all --full
```

(Warning: this wipes the current feed directory and starts from scratch.)

---

## 6. Version‑specific bugs

| Version | Symptom | Known fix |
|---------|---------|-----------|
| **GVM ≤ 20.08** | `greenbone-nvt-sync` would sometimes leave a stale lock after an interrupted run, leading to “in‑progress” forever. | Upgrade to **GVM 21.04+** (the `greenbone-feed-sync` script replaced the old sync tools). |
| **GVM 21.04** | On systems with **IPv6‑only** DNS resolvers, rsync would try IPv6 first, time‑out, then fall back to IPv4 – appearing to stall. | Add `-4` to the rsync call: `greenbone-feed-sync --rsync-options="-4"` or disable IPv6 for the host. |
| **GVM 22.04** | `gvmd_data` sync sometimes hung on the **CPE dictionary** because of a malformed JSON entry introduced in the feed. | Update gvmd to the latest patch (`sudo apt-get install gvm gvmd`). |

If you are on an older distro (e.g., **Kali 2022.3** or **Ubuntu 20.04** with the old `openvas` packages), consider **upgrading to the latest stable GVM release** (the official packages from the Greenbone Community Feed or the `gvm-libs` PPA). That alone solves many “feed‑stuck” mysteries.

---

## 7. Practical “first‑aid” checklist

1. **Stop any running syncs**  

   ```bash
   sudo pkill -f greenbone-.*sync
   ```

2. **Remove stale lock**  

   ```bash
   sudo rm -f /var/lib/gvm/feed.lock
   ```

3. **Verify network**  

   ```bash
   ping -c5 feed.greenbone.net
   curl -I https://feed.greenbone.net/
   # Optional: test rsync directly
   rsync -avz --progress rsync://feed.greenbone.net:/feed/ /tmp/gvmd‑test/
   ```

4. **Check disk**  

   ```bash
   df -h /var/lib/gvm
   iostat -xz 5 5   # look for high await times
   ```

5. **Ensure time sync & GPG key**  

   ```bash
   timedatectl status
   wget -qO- https://www.greenbone.net/GBCommunitySigningKey.asc | sudo -u gvm gpg --import
   ```

6. **Run the feeds one by one (verbose)**  

   ```bash
   sudo -u gvm greenbone-nvt-sync      --verbose
   sudo -u gvm greenbone-scap-sync     --verbose
   sudo -u gvm greenbone-certdata-sync --verbose
   sudo -u gvm greenbone-feed-sync     --verbose   # updates gvmd_data
   ```

   Watch the output – you’ll see which step is actually consuming time.

7. **Restart the systemd timer (or enable it if disabled)**  

   ```bash
   sudo systemctl enable --now greenbone-feed-sync.timer
   sudo systemctl status greenbone-feed-sync.service
   ```

8. **Verify status**  

   ```bash
   gvm-feed-status   # or: sudo -u gvm greenbone-feed-sync --status
   ```

   You should now see `SCAP: ok`, `CERT: ok`, `gvmd_data: ok`.

---

## 8. If after all this it’s still “stuck”

- **Collect logs**  

  ```bash
  sudo journalctl -u greenbone-feed-sync.service -b
  sudo cat /var/log/gvm/gvmd.log | grep -i sync
  ```

- **Look for specific error lines** (e.g., “rsync: connection timed out”, “gpg: verification failed”, “No space left on device”, “Permission denied”).

- **Consider a clean re‑install** (especially on a test box) – remove the whole feed directory and start fresh:

  ```bash
  sudo systemctl stop gvmd
  sudo rm -rf /var/lib/gvm/*
  sudo -u gvm greenbone-feed-sync --type=all --full
  sudo systemctl start gvmd
  ```

- **Post the snippet** on the Greenbone Community Forum or open a GitHub issue with the log tail.  The developers are quite responsive when you include the version (`gvm-feed-sync --version`) and the exact error messages.

---

### TL;DR

- **Why it’s slow:** huge files, network bandwidth/latency, firewall/Rsync port, disk I/O, lock contention, or outdated software.
- **What to do now:** stop any stray syncs, delete a stale lock, verify network & time sync, run each feed manually with `--verbose`, and watch for the real bottleneck.  If the problem is purely bandwidth, schedule the sync for off‑peak or limit bandwidth; if it’s a lock, clean it and rerun; if it’s time‑skew or GPG, fix the clock and import the key.

Once those steps are completed, the “update in progress” state should disappear and the feeds will be marked **OK**, after which your GVM scanner will again have the latest NVT/SCAP/CERT data.  

Good luck, and let me know if any particular step throws an error—happy to dive into the log lines together!
