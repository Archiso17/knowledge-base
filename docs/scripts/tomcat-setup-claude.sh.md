```bash

#!/bin/bash
set -euo pipefail
# Tomcat Setup Claude.Sh
#  Enterprise Apache Tomcat Manager
#  OS        : AlmaLinux 9 · RHEL 9 · Rocky Linux 9
#  Standard  : Fortune 500 / production-grade deployment patterns
#  Usage     : sudo bash tomcat-manager.sh
#              TOMCAT_VERSION=10.1.30 JVM_XMX=8g sudo bash tomcat-manager.sh
# ==============================================================================

# ── Output Helpers ─────────────────────────────────────────────────────────────
RED='\033[1;31m'; GREEN='\033[1;32m'; YELLOW='\033[1;33m'
CYAN='\033[1;36m'; BOLD='\033[1m'; RESET='\033[0m'

err()     { echo -e "${RED}[ERROR]${RESET}   $*" >&2; exit 1; }
info()    { echo -e "${GREEN}[INFO]${RESET}    $*"; }
warn()    { echo -e "${YELLOW}[WARN]${RESET}    $*"; }
section() { echo -e "\n${CYAN}${BOLD}──── $* ────${RESET}"; }
ok()      { echo -e "${GREEN}[  OK  ]${RESET}  $*"; }
step()    { echo -e "  ${BOLD}→${RESET} $*"; }

# ── Global Configuration ───────────────────────────────────────────────────────
# All variables are overridable via environment before invoking.
# Example:  TOMCAT_VERSION=10.1.30 TOMCAT_PORT_HTTP=9090 sudo bash tomcat-manager.sh

TOMCAT_VERSION="${TOMCAT_VERSION:-10.1.24}"
TOMCAT_MAJOR="${TOMCAT_VERSION%%.*}"
TOMCAT_USER="tomcat"
TOMCAT_GROUP="tomcat"
TOMCAT_HOME="/opt/tomcat"
TOMCAT_SERVICE="tomcat"
TOMCAT_PORT_HTTP="${TOMCAT_PORT_HTTP:-8080}"
TOMCAT_PORT_SHUTDOWN="-1"                         # Hardened: shutdown port disabled
TOMCAT_AJP_ENABLED="${TOMCAT_AJP_ENABLED:-false}" # AJP off by default (CVE-2020-1938)

TOMCAT_BASE_URL="https://archive.apache.org/dist/tomcat/tomcat-${TOMCAT_MAJOR}/v${TOMCAT_VERSION}/bin"
TOMCAT_ARCHIVE="apache-tomcat-${TOMCAT_VERSION}.tar.gz"
TOMCAT_DOWNLOAD_URL="${TOMCAT_BASE_URL}/${TOMCAT_ARCHIVE}"
TOMCAT_CHECKSUM_URL="${TOMCAT_BASE_URL}/${TOMCAT_ARCHIVE}.sha512"

BACKUP_DIR="/opt/tomcat_backups"
LOG_FILE="/var/log/tomcat-installer.log"
LAST_BACKUP_FILE=""  # Populated by backup_tomcat(); consumed by upgrade_tomcat()
TMP_DIR=""           # Set dynamically; cleaned by EXIT trap

# ── JVM Production Tuning (all overridable via env) ────────────────────────────
JVM_XMS="${JVM_XMS:-512m}"
JVM_XMX="${JVM_XMX:-2g}"
JVM_GC_FLAGS="${JVM_GC_FLAGS:--XX:+UseG1GC -XX:MaxGCPauseMillis=200 -XX:G1HeapRegionSize=16m}"
JVM_EXTRA="${JVM_EXTRA:--Djava.awt.headless=true \
  -Dfile.encoding=UTF-8 \
  -Djava.security.egd=file:/dev/./urandom \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:+ExitOnOutOfMemoryError \
  -XX:+UseContainerSupport}"

JAVA_HOME_DETECT=""  # Resolved by detect_java()

# ── Session-wide Log ───────────────────────────────────────────────────────────
mkdir -p "$(dirname "${LOG_FILE}")"
exec > >(tee -a "${LOG_FILE}") 2>&1
info "Session log: ${LOG_FILE}"

# ── Cleanup Trap ───────────────────────────────────────────────────────────────
cleanup() {
  if -n "${TMP_DIR}" && -d "${TMP_DIR}"; then
    rm -rf "${TMP_DIR}"
    step "Temp directory cleaned up"
  fi
}
trap cleanup EXIT

# ==============================================================================
# SECTION 1 — PREFLIGHT CHECKS
# ==============================================================================
run_preflight_checks() {
  section "Preflight Checks"

  # ── Root ──
  $EUID -ne 0 && err "Must be run as root. Use: sudo bash $0"
  ok "Running as root"

  # ── OS ──
  if -f /etc/os-release; then
    # shellcheck source=/dev/null
    source /etc/os-release
    case "${ID:-}" in
      almalinux|rhel|rocky)
        ok "Supported OS: ${PRETTY_NAME}"
        ;;
      *)
        warn "Untested OS: ${PRETTY_NAME:-unknown}. Proceeding with caution."
        ;;
    esac
  else
    warn "Cannot detect OS — /etc/os-release missing."
  fi

  # ── Required Commands ──
  local REQUIRED_CMDS=(curl tar sha512sum python3 systemctl firewall-cmd)
  local MISSING_CMDS=()
  for cmd in "${REQUIRED_CMDS[@]}"; do
    command -v "${cmd}" > /dev/null 2>&1 || MISSING_CMDS+=("${cmd}")
  done
  [[ ${#MISSING_CMDS[@]} -ne 0 ]] && \
    err "Missing commands: ${MISSING_CMDS[*]}. Install them and retry."
  ok "All required commands present"

  # ── Internet ──
  step "Checking connectivity to archive.apache.org..."
  if ! curl -s --max-time 10 -o /dev/null https://archive.apache.org; then
    err "Cannot reach archive.apache.org. Check your network/proxy settings."
  fi
  ok "Network connectivity confirmed"

  # ── Java ──
  detect_java
}

# ==============================================================================
# SECTION 2 — JAVA DETECTION
# ==============================================================================
detect_java() {
  section "Java Detection"

  command -v java > /dev/null 2>&1 || \
    err "Java not found. Install Java 11+ before running this script."

  local JAVA_VERSION_FOUND JAVA_MAJOR
  JAVA_VERSION_FOUND=$(java -version 2>&1 | awk -F'"' '/version/ {print $2}')
  JAVA_MAJOR=$(echo "${JAVA_VERSION_FOUND}" | cut -d'.' -f1)

  if "${JAVA_MAJOR}" -lt 11; then
    err "Tomcat ${TOMCAT_MAJOR} requires Java 11+. Found: ${JAVA_VERSION_FOUND}. Upgrade first."
  fi

  JAVA_HOME_DETECT=$(dirname "$(dirname "$(readlink -f "$(command -v java)")")")
  ok "Java ${JAVA_VERSION_FOUND} detected"
  ok "JAVA_HOME → ${JAVA_HOME_DETECT}"
}

# ==============================================================================
# SECTION 3 — SYSTEM USER
# ==============================================================================
create_tomcat_user() {
  section "System User Setup"

  if getent group "${TOMCAT_GROUP}" > /dev/null 2>&1; then
    warn "Group '${TOMCAT_GROUP}' already exists — skipping"
  else
    groupadd --system "${TOMCAT_GROUP}"
    ok "System group '${TOMCAT_GROUP}' created"
  fi

  if id "${TOMCAT_USER}" &>/dev/null; then
    warn "User '${TOMCAT_USER}' already exists — skipping"
  else
    useradd  --system \
             --gid "${TOMCAT_GROUP}" \
             --home-dir "${TOMCAT_HOME}" \
             --no-create-home \
             --shell /sbin/nologin \
             --comment "Apache Tomcat Service Account" \
             "${TOMCAT_USER}"
    ok "System user '${TOMCAT_USER}' created (no login shell, no home)"
  fi
}

# ==============================================================================
# SECTION 4 — DOWNLOAD & CHECKSUM VERIFICATION
# ==============================================================================
download_and_verify() {
  section "Download & SHA-512 Integrity Check"

  TMP_DIR=$(mktemp -d) || err "Failed to create temp directory"
  step "Temp directory: ${TMP_DIR}"

  step "Downloading Apache Tomcat ${TOMCAT_VERSION}..."
  curl -L \
       --progress-bar \
       --retry 3 \
       --retry-delay 5 \
       --retry-connrefused \
       -o "${TMP_DIR}/${TOMCAT_ARCHIVE}" \
       "${TOMCAT_DOWNLOAD_URL}" \
    || err "Download failed. Verify version '${TOMCAT_VERSION}' exists at ${TOMCAT_BASE_URL}"
  ok "Archive downloaded"

  step "Fetching official SHA-512 checksum..."
  curl -sL \
       --retry 3 \
       -o "${TMP_DIR}/${TOMCAT_ARCHIVE}.sha512" \
       "${TOMCAT_CHECKSUM_URL}" \
    || err "Checksum file download failed"

  local EXPECTED_HASH ACTUAL_HASH
  # Apache format: "<hash>  <filename>" or just "<hash>"
  EXPECTED_HASH=$(awk '{print tolower($1)}' "${TMP_DIR}/${TOMCAT_ARCHIVE}.sha512")
  ACTUAL_HASH=$(sha512sum "${TMP_DIR}/${TOMCAT_ARCHIVE}" | awk '{print tolower($1)}')

  if "${EXPECTED_HASH}" != "${ACTUAL_HASH}"; then
    err "SHA-512 MISMATCH — archive may be corrupted or tampered.\n  Expected : ${EXPECTED_HASH}\n  Got      : ${ACTUAL_HASH}"
  fi
  ok "SHA-512 checksum verified — archive is authentic"
}

# ==============================================================================
# SECTION 5 — EXTRACT & DIRECTORY STRUCTURE
# ==============================================================================
extract_and_setup() {
  section "Extract & Directory Structure"

  step "Extracting to ${TOMCAT_HOME}..."
  mkdir -p "${TOMCAT_HOME}"
  tar -xzf "${TMP_DIR}/${TOMCAT_ARCHIVE}" \
      -C "${TOMCAT_HOME}" \
      --strip-components=1 \
    || err "Extraction failed"
  ok "Extracted to ${TOMCAT_HOME}"

  # Ensure production directories exist
  mkdir -p "${TOMCAT_HOME}"/{logs,work,temp,webapps,conf}

  # ── Strict permissions ──
  # Owner: tomcat. No world access anywhere.
  chown -R "${TOMCAT_USER}":"${TOMCAT_GROUP}" "${TOMCAT_HOME}"
  find "${TOMCAT_HOME}" -type d -exec chmod 750 {} \;
  find "${TOMCAT_HOME}" -type f -exec chmod 640 {} \;
  # Scripts need execute bit for the service account
  chmod 750 "${TOMCAT_HOME}"/bin/*.sh
  ok "Permissions: 750 dirs · 640 files · 750 scripts (no world access)"
}

# ==============================================================================
# SECTION 6 — JVM TUNING (setenv.sh)
# ==============================================================================
configure_jvm() {
  section "JVM Tuning — setenv.sh"

  local HEAP_DUMP_PATH="${TOMCAT_HOME}/logs"

  cat > "${TOMCAT_HOME}/bin/setenv.sh" << EOF
#!/bin/bash
# ==============================================================
# Production JVM Configuration
# Managed by: tomcat-manager.sh — do not edit manually.
# Re-run the installer with desired env vars to regenerate.
# ==============================================================

export JAVA_HOME="${JAVA_HOME_DETECT}"

# ── Heap & GC ──
CATALINA_OPTS="\${CATALINA_OPTS:-}"
CATALINA_OPTS="\${CATALINA_OPTS} -server"
CATALINA_OPTS="\${CATALINA_OPTS} -Xms${JVM_XMS}"
CATALINA_OPTS="\${CATALINA_OPTS} -Xmx${JVM_XMX}"
CATALINA_OPTS="\${CATALINA_OPTS} ${JVM_GC_FLAGS}"

# ── Reliability & Observability ──
CATALINA_OPTS="\${CATALINA_OPTS} -XX:+HeapDumpOnOutOfMemoryError"
CATALINA_OPTS="\${CATALINA_OPTS} -XX:HeapDumpPath=${HEAP_DUMP_PATH}"
CATALINA_OPTS="\${CATALINA_OPTS} -XX:+ExitOnOutOfMemoryError"

# ── Container awareness ──
CATALINA_OPTS="\${CATALINA_OPTS} -XX:+UseContainerSupport"

# ── General ──
CATALINA_OPTS="\${CATALINA_OPTS} ${JVM_EXTRA}"

# ── JMX disabled (use APM agent instead in production) ──
CATALINA_OPTS="\${CATALINA_OPTS} -Dcom.sun.management.jmxremote=false"

export CATALINA_OPTS
export CATALINA_PID="${TOMCAT_HOME}/temp/tomcat.pid"
EOF

  chown "${TOMCAT_USER}":"${TOMCAT_GROUP}" "${TOMCAT_HOME}/bin/setenv.sh"
  chmod 750 "${TOMCAT_HOME}/bin/setenv.sh"

  ok "setenv.sh created"
  step "Heap  : ${JVM_XMS} (min) → ${JVM_XMX} (max)"
  step "GC    : G1GC · MaxGCPauseMillis=200"
  step "OOM   : HeapDump + ExitOnOOM enabled"
  step "JMX   : disabled (use APM/Prometheus JMX exporter separately)"
}

# ==============================================================================
# SECTION 7 — SECURITY HARDENING (server.xml)
# ==============================================================================
harden_server_xml() {
  section "Security Hardening — server.xml"

  local CONF="${TOMCAT_HOME}/conf/server.xml"
  -f "${CONF}" || err "server.xml not found at ${CONF}"

  # Always back up original before touching
  cp "${CONF}" "${CONF}.orig"
  step "Original backed up to ${CONF}.orig"

  # Use Python 3 (available on AlmaLinux 9 by default) for safe XML manipulation.
  # sed-based XML editing is fragile — Python preserves structure correctly.
  python3 - \
    "${CONF}" \
    "${TOMCAT_PORT_HTTP}" \
    "${TOMCAT_PORT_SHUTDOWN}" << 'PYEOF'
import sys
import xml.etree.ElementTree as ET

conf_path    = sys.argv[1]
http_port    = sys.argv[2]
shutdown_port = sys.argv[3]

tree = ET.parse(conf_path)
root = tree.getroot()

# 1. Disable shutdown port (prevents remote shutdown exploit)
root.set('port', shutdown_port)
root.set('shutdown', 'DISABLED')

# 2. Harden connectors
for service in root.findall('Service'):
    connectors = service.findall('Connector')
    for connector in connectors:
        protocol = connector.get('protocol', '')
        if 'AJP' in protocol:
            # Remove AJP entirely — CVE-2020-1938 (Ghostcat) mitigation
            service.remove(connector)
            print("  → AJP connector removed (Ghostcat CVE-2020-1938 mitigated)")
        else:
            # Harden the HTTP connector
            connector.set('port',              http_port)
            connector.set('server',            'Apache')       # Masks Tomcat identity
            connector.set('xpoweredBy',        'false')        # No X-Powered-By header
            connector.set('URIEncoding',       'UTF-8')
            connector.set('maxThreads',        '400')
            connector.set('minSpareThreads',   '25')
            connector.set('acceptCount',       '100')
            connector.set('connectionTimeout', '20000')
            connector.set('maxHttpHeaderSize', '8192')
            connector.set('compression',       'off')          # Nginx handles compression
            connector.set('allowTrace',        'false')        # Disable HTTP TRACE method
            connector.set('secure',            'false')        # TLS handled by Nginx/LB
            print(f"  → HTTP Connector hardened on port {http_port}")

# 3. Strip default comments that leak server info (optional — keeps file clean)
ET.indent(tree, space='    ')
tree.write(conf_path, xml_declaration=True, encoding='UTF-8')
print("  → server.xml written successfully")
PYEOF

  ok "Shutdown port → -1 (disabled)"
  ok "AJP connector removed"
  ok "HTTP Connector: version hidden, TRACE off, header size capped"
}

# ==============================================================================
# SECTION 8 — REMOVE DEFAULT WEBAPPS
# ==============================================================================
remove_default_webapps() {
  section "Default Webapp Removal"

  local WEBAPPS_DIR="${TOMCAT_HOME}/webapps"
  # These expose version info, admin surfaces, and sample vulnerabilities
  local TO_REMOVE=(ROOT examples docs manager host-manager)

  for app in "${TO_REMOVE[@]}"; do
    if -d "${WEBAPPS_DIR}/${app}"; then
      rm -rf "${WEBAPPS_DIR:?}/${app}"
      step "Removed: ${app}"
    fi
  done
  ok "All default webapps removed (attack surface minimised)"
}

# ==============================================================================
# SECTION 9 — SYSTEMD SERVICE (hardened unit)
# ==============================================================================
configure_systemd() {
  section "systemd Service Unit"

  cat > "/etc/systemd/system/${TOMCAT_SERVICE}.service" << EOF
# ==============================================================
# Apache Tomcat ${TOMCAT_VERSION} — Production systemd Unit
# Managed by tomcat-manager.sh — do not edit manually.
# ==============================================================
[Unit]
Description=Apache Tomcat ${TOMCAT_VERSION} Web Application Server
Documentation=https://tomcat.apache.org/tomcat-${TOMCAT_MAJOR}.0-doc/
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
User=${TOMCAT_USER}
Group=${TOMCAT_GROUP}

Environment="JAVA_HOME=${JAVA_HOME_DETECT}"
Environment="CATALINA_HOME=${TOMCAT_HOME}"
Environment="CATALINA_BASE=${TOMCAT_HOME}"
Environment="CATALINA_PID=${TOMCAT_HOME}/temp/tomcat.pid"

ExecStart=${TOMCAT_HOME}/bin/startup.sh
ExecStop=${TOMCAT_HOME}/bin/shutdown.sh

# Restart policy — auto-recover from crashes, but not config errors
Restart=on-failure
RestartSec=15
StartLimitBurst=5
StartLimitIntervalSec=120

# ── systemd Hardening Directives ──────────────────────────────
# Isolate /tmp so Tomcat cannot read other services' temp files
PrivateTmp=true

# Prevent privilege escalation via setuid/setgid binaries
NoNewPrivileges=true

# Mount / and /usr as read-only; allow writes only where needed
ProtectSystem=strict
ReadWritePaths=${TOMCAT_HOME}/logs
ReadWritePaths=${TOMCAT_HOME}/work
ReadWritePaths=${TOMCAT_HOME}/temp
ReadWritePaths=${TOMCAT_HOME}/webapps

# Block access to /home and /root
ProtectHome=true

# Prevent kernel tunable tampering
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true

# Block real-time scheduling (prevents CPU starvation attacks)
RestrictRealtime=true

# ── Limits ────────────────────────────────────────────────────
# Open file descriptors — critical for high-concurrency apps
LimitNOFILE=65536
# Max processes spawnable by tomcat user
LimitNPROC=4096

TimeoutStartSec=120
TimeoutStopSec=60

[Install]
WantedBy=multi-user.target
EOF

  systemctl daemon-reload
  systemctl enable "${TOMCAT_SERVICE}"
  ok "Unit created: /etc/systemd/system/${TOMCAT_SERVICE}.service"
  ok "Service enabled — will auto-start on boot"
}

# ==============================================================================
# SECTION 10 — FIREWALL (internal zone only — never public)
# ==============================================================================
configure_firewall() {
  section "Firewall Configuration"

  if ! systemctl is-active --quiet firewalld; then
    warn "firewalld is not running — skipping. Restrict port ${TOMCAT_PORT_HTTP} manually."
    return
  fi

  # Remove from public zone (Tomcat must NEVER be directly internet-facing)
  firewall-cmd --zone=public --remove-port="${TOMCAT_PORT_HTTP}/tcp" --permanent 2>/dev/null \
    && step "Port ${TOMCAT_PORT_HTTP} removed from public zone" || true

  # Expose only on internal zone (reachable only by Nginx/LB on the same network)
  firewall-cmd --zone=internal --add-port="${TOMCAT_PORT_HTTP}/tcp" --permanent \
    || warn "Could not add internal zone rule — check firewalld zones"

  firewall-cmd --reload
  ok "Port ${TOMCAT_PORT_HTTP} → internal zone only (NOT public)"
  step "Tomcat is never directly internet-facing. Route via Nginx → Tomcat."
}

# ==============================================================================
# SECTION 11 — LOG ROTATION
# ==============================================================================
configure_logrotate() {
  section "Log Rotation (logrotate)"

  cat > "/etc/logrotate.d/${TOMCAT_SERVICE}" << EOF
# Apache Tomcat log rotation — managed by tomcat-manager.sh
${TOMCAT_HOME}/logs/*.log
${TOMCAT_HOME}/logs/*.txt
${TOMCAT_HOME}/logs/*.out {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    copytruncate
    dateext
    dateformat -%Y%m%d-%H%M%S
    su ${TOMCAT_USER} ${TOMCAT_GROUP}
}
EOF

  ok "Logrotate config: daily rotation · 30-day retention · gzip compressed"
}

# ==============================================================================
# SECTION 12 — POST-INSTALL HEALTH CHECK
# ==============================================================================
post_install_healthcheck() {
  section "Post-Install Health Check"

  step "Starting Tomcat service..."
  systemctl start "${TOMCAT_SERVICE}" \
    || err "Failed to start. Debug: journalctl -u ${TOMCAT_SERVICE} -n 50"

  step "Waiting for Tomcat to accept connections (timeout: 60s)..."
  local retries=0
  local max_retries=12

  while ${retries} -lt ${max_retries}; do
    if curl -sf --max-time 5 "http://127.0.0.1:${TOMCAT_PORT_HTTP}" > /dev/null 2>&1; then
      ok "Tomcat is responding on port ${TOMCAT_PORT_HTTP}"
      break
    fi
    retries=$((retries + 1))
    step "Attempt ${retries}/${max_retries} — waiting 5s..."
    sleep 5
  done

  if ${retries} -eq ${max_retries}; then
    warn "Tomcat did not respond within 60s. Service may still be initialising."
    warn "Check: journalctl -u ${TOMCAT_SERVICE} -n 50"
    warn "Check: tail -f ${TOMCAT_HOME}/logs/catalina.out"
  fi

  # Print summary
  echo ""
  echo -e "${CYAN}${BOLD}──── Installation Summary ────${RESET}"
  info "  Version   : Apache Tomcat ${TOMCAT_VERSION}"
  info "  Home      : ${TOMCAT_HOME}"
  info "  User      : ${TOMCAT_USER} (no shell, no home)"
  info "  Port      : ${TOMCAT_PORT_HTTP} (internal zone only)"
  info "  JVM Heap  : ${JVM_XMS} min → ${JVM_XMX} max"
  info "  Systemd   : systemctl {start|stop|restart|status} ${TOMCAT_SERVICE}"
  info "  App logs  : ${TOMCAT_HOME}/logs/catalina.out"
  info "  Installer log: ${LOG_FILE}"
  echo -e "${CYAN}${BOLD}──────────────────────────────${RESET}"
}

# ==============================================================================
# ORCHESTRATORS — install / backup / uninstall / upgrade
# ==============================================================================

install_tomcat() {
  section "Installing Apache Tomcat ${TOMCAT_VERSION}"

  if -d "${TOMCAT_HOME}" && -f "${TOMCAT_HOME}/bin/catalina.sh"; then
    warn "Tomcat is already installed at ${TOMCAT_HOME}."
    read -rp "  Overwrite existing installation? (yes/no): " confirm
    "${confirm}" == "yes" || { info "Aborted."; return; }
    systemctl stop "${TOMCAT_SERVICE}" 2>/dev/null || true
    rm -rf "${TOMCAT_HOME}"
    info "Existing installation removed"
  fi

  create_tomcat_user
  download_and_verify
  extract_and_setup
  configure_jvm
  harden_server_xml
  remove_default_webapps
  configure_systemd
  configure_firewall
  configure_logrotate
  post_install_healthcheck
}

# ------------------------------------------------------------------------------
backup_tomcat() {
  section "Backup"

  -d "${TOMCAT_HOME}" || err "No Tomcat installation found at ${TOMCAT_HOME}"

  local TIMESTAMP
  TIMESTAMP=$(date +%Y%m%d_%H%M%S)
  local BACKUP_FILE="${BACKUP_DIR}/tomcat_backup_${TIMESTAMP}.tar.gz"

  mkdir -p "${BACKUP_DIR}"
  step "Creating backup archive..."

  # Exclude runtime-generated dirs (work, temp) and verbose logs
  tar -czf "${BACKUP_FILE}" \
      --exclude="${TOMCAT_HOME}/work" \
      --exclude="${TOMCAT_HOME}/temp" \
      --exclude="${TOMCAT_HOME}/logs" \
      "${TOMCAT_HOME}" \
    || err "Backup failed"

  # Store path in global so upgrade_tomcat() can reference it without subshell
  LAST_BACKUP_FILE="${BACKUP_FILE}"
  ok "Backup saved: ${LAST_BACKUP_FILE}"
  step "Size: $(du -sh "${LAST_BACKUP_FILE}" | cut -f1)"
}

# ------------------------------------------------------------------------------
uninstall_tomcat() {
  section "Uninstalling Apache Tomcat"

  read -rp "  This is irreversible. Proceed? (yes/no): " confirm
  "${confirm}" == "yes" || { info "Aborted."; return; }

  step "Stopping service..."
  systemctl stop "${TOMCAT_SERVICE}" 2>/dev/null \
    && ok "Service stopped" || warn "Service was not running"
  systemctl disable "${TOMCAT_SERVICE}" 2>/dev/null || true

  step "Removing systemd unit..."
  rm -f "/etc/systemd/system/${TOMCAT_SERVICE}.service"
  systemctl daemon-reload
  ok "systemd unit removed"

  step "Removing installation directory..."
  rm -rf "${TOMCAT_HOME}"
  ok "${TOMCAT_HOME} removed"

  step "Removing logrotate config..."
  rm -f "/etc/logrotate.d/${TOMCAT_SERVICE}"
  ok "Logrotate config removed"

  step "Removing firewall rules..."
  if systemctl is-active --quiet firewalld; then
    firewall-cmd --zone=internal --remove-port="${TOMCAT_PORT_HTTP}/tcp" --permanent 2>/dev/null || true
    firewall-cmd --reload
    ok "Firewall rule removed"
  fi

  step "Removing system user and group..."
  userdel  "${TOMCAT_USER}"  2>/dev/null && ok "User '${TOMCAT_USER}' removed"  || warn "User not found"
  groupdel "${TOMCAT_GROUP}" 2>/dev/null && ok "Group '${TOMCAT_GROUP}' removed" || warn "Group not found"

  ok "Apache Tomcat has been completely removed from the system"
}

# ------------------------------------------------------------------------------
upgrade_tomcat() {
  section "Upgrading Apache Tomcat → ${TOMCAT_VERSION}"

  -d "${TOMCAT_HOME}" || \
    err "No Tomcat installation found at ${TOMCAT_HOME}. Run Install first."

  # Step 1: Backup existing installation
  info "Backing up before upgrade..."
  backup_tomcat
  info "Backup at: ${LAST_BACKUP_FILE}"

  # Step 2: Stop service
  step "Stopping service..."
  systemctl stop "${TOMCAT_SERVICE}" 2>/dev/null || true
  ok "Service stopped"

  # Step 3: Preserve webapps and custom config files
  step "Preserving webapps and custom configuration..."
  local PRESERVE_DIR
  PRESERVE_DIR=$(mktemp -d)

  -d "${TOMCAT_HOME}/webapps" && \
    cp -r "${TOMCAT_HOME}/webapps/." "${PRESERVE_DIR}/webapps/"
  -f "${TOMCAT_HOME}/conf/tomcat-users.xml" && \
    cp "${TOMCAT_HOME}/conf/tomcat-users.xml" "${PRESERVE_DIR}/"
  -f "${TOMCAT_HOME}/conf/web.xml" && \
    cp "${TOMCAT_HOME}/conf/web.xml" "${PRESERVE_DIR}/web.xml.custom"
  ok "Preserved: webapps, tomcat-users.xml, web.xml"

  # Step 4: Remove old binaries (keep user/group)
  rm -rf "${TOMCAT_HOME}"
  ok "Old installation binaries removed"

  # Step 5: Fresh download, extract, configure
  download_and_verify
  extract_and_setup
  configure_jvm
  harden_server_xml
  remove_default_webapps

  # Step 6: Restore preserved files
  step "Restoring webapps..."
  if -d "${PRESERVE_DIR}/webapps"; then
    cp -r "${PRESERVE_DIR}/webapps/." "${TOMCAT_HOME}/webapps/"
  fi
  -f "${PRESERVE_DIR}/tomcat-users.xml" && \
    cp "${PRESERVE_DIR}/tomcat-users.xml" "${TOMCAT_HOME}/conf/"
  -f "${PRESERVE_DIR}/web.xml.custom" && \
    cp "${PRESERVE_DIR}/web.xml.custom" "${TOMCAT_HOME}/conf/web.xml"

  chown -R "${TOMCAT_USER}":"${TOMCAT_GROUP}" "${TOMCAT_HOME}"
  rm -rf "${PRESERVE_DIR}"
  ok "Webapps and configuration restored"

  # Step 7: Reload systemd (version may have changed in description)
  configure_systemd
  configure_logrotate
  post_install_healthcheck

  info "Upgrade complete. Rollback backup: ${LAST_BACKUP_FILE}"
}

# ------------------------------------------------------------------------------
show_status() {
  section "Tomcat Status"
  echo ""

  # Service status
  if systemctl is-active --quiet "${TOMCAT_SERVICE}"; then
    ok "Service         : RUNNING"
  else
    warn "Service         : STOPPED"
  fi

  if systemctl is-enabled --quiet "${TOMCAT_SERVICE}" 2>/dev/null; then
    ok "Auto-start      : ENABLED"
  else
    warn "Auto-start      : DISABLED"
  fi

  # Version detection from RELEASE-NOTES
  if -f "${TOMCAT_HOME}/RELEASE-NOTES"; then
    local INSTALLED_VERSION
    INSTALLED_VERSION=$(grep -m1 "Apache Tomcat" "${TOMCAT_HOME}/RELEASE-NOTES" 2>/dev/null \
      | awk '{print $NF}' || echo "Unknown")
    info "Installed ver.  : ${INSTALLED_VERSION}"
  fi

  info "Installation    : ${TOMCAT_HOME}"
  info "HTTP port       : ${TOMCAT_PORT_HTTP}"

  # Last 10 journal entries
  echo ""
  info "Recent journal entries:"
  journalctl -u "${TOMCAT_SERVICE}" -n 10 --no-pager 2>/dev/null || warn "No journal entries found"
}

# ==============================================================================
# MAIN MENU
# ==============================================================================
main() {
  run_preflight_checks

  echo ""
  echo -e "${CYAN}${BOLD}╔═══════════════════════════════════════════════╗${RESET}"
  echo -e "${CYAN}${BOLD}║   Enterprise Apache Tomcat Manager            ║${RESET}"
  echo -e "${CYAN}${BOLD}║   Tomcat v${TOMCAT_VERSION}  ·  AlmaLinux 9               ║${RESET}"
  echo -e "${CYAN}${BOLD}╚═══════════════════════════════════════════════╝${RESET}"
  echo ""
  echo "  1)  Install Tomcat"
  echo "  2)  Uninstall Tomcat"
  echo "  3)  Upgrade Tomcat"
  echo "  4)  Backup Tomcat"
  echo "  5)  Show Status"
  echo ""
  read -rp "Enter your choice [1-5]: " choice
  echo ""

  case "${choice}" in
    1) install_tomcat  ;;
    2) uninstall_tomcat ;;
    3) upgrade_tomcat  ;;
    4) backup_tomcat   ;;
    5) show_status     ;;
    *)
      err "Invalid choice '${choice}'. Run the script again and select 1–5."
      ;;
  esac
}

main "$@"
```
