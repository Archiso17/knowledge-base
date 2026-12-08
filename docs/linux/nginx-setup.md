# NGINX Source Build & Install Script

sudo dnf groupinstall "Development Tools" -y
sudo dnf install epel-release -y

sudo dnf install libxml2-devel libxslt-devel -y
sudo dnf install gd-devel -y

git clone https://github.com/leev/ngx_http_geoip2_module.git

./configure --add-dynamic-module=../ngx_http_geoip2_module

sudo dnf install libmaxminddb -y

```bash
#!/bin/bash
#================================================================
# NGINX Source Build & Install Script
# Dynamically configurable, with error handling and logging.
#================================================================
set -euo pipefail

# ──────────────────── Configuration ────────────────────
# Versions — update these to upgrade components
NGINX_VERSION="${NGINX_VERSION:-1.27.0}"
PCRE2_VERSION="${PCRE2_VERSION:-10.37}"
ZLIB_VERSION="${ZLIB_VERSION:-1.3.1}"
OPENSSL_VERSION="${OPENSSL_VERSION:-3.5.0}"

# Paths
BUILD_DIR="${BUILD_DIR:-/opt/nginx}"
BACKUP_DIR="${BACKUP_DIR:-/opt}"
NGINX_CONF_DIR="/etc/nginx"
NGINX_CACHE_DIR="/var/cache/nginx"
NGINX_LOG_DIR="/var/log/nginx"
SYSTEMD_UNIT="/etc/systemd/system/nginx.service"
MODULES_DIR="/usr/lib64/nginx/modules"
OLD_NGINX_BACKUP="/tmp/nginx-lowv"
HEADERS_MORE_REPO="https://github.com/openresty/headers-more-nginx-module.git"
GEOIP2="https://github.com/leev/ngx_http_geoip2_module.git"

# Build label
BUILD_LABEL="${BUILD_LABEL:-rhel}"

# CPU cores for parallel make
MAKE_JOBS="${MAKE_JOBS:-$(nproc)}"

# ──────────────────── Download URLs ────────────────────
NGINX_URL="https://nginx.org/download/nginx-${NGINX_VERSION}.tar.gz"
PCRE2_URL="https://ftp.exim.org/pub/pcre/pcre2-${PCRE2_VERSION}.tar.gz"
ZLIB_URL="https://zlib.net/fossils/zlib-${ZLIB_VERSION}.tar.gz"
OPENSSL_URL="https://github.com/openssl/openssl/releases/download/openssl-${OPENSSL_VERSION}/openssl-${OPENSSL_VERSION}.tar.gz"

# ──────────────────── Helpers ────────────────────
log()   { echo -e "\e[32m[INFO]\e[0m  $(date '+%H:%M:%S') — $*"; }
warn()  { echo -e "\e[33m[WARN]\e[0m  $(date '+%H:%M:%S') — $*"; }
err()   { echo -e "\e[31m[ERROR]\e[0m $(date '+%H:%M:%S') — $*" >&2; }
die()   { err "$@"; exit 1; }

check_root() {
    $EUID -eq 0 || die "This script must be run as root."
}

download_and_extract() {
    local url="$1" dest_dir="$2" label="$3"
    local filename="${url##*/}"
    log "Downloading ${label} (${filename})..."
    wget -q --show-progress -O "${dest_dir}/${filename}" "${url}" \
        || die "Failed to download ${label} from ${url}"
    log "Extracting ${filename}..."
    tar -xzf "${dest_dir}/${filename}" -C "${dest_dir}" \
        || die "Failed to extract ${filename}"
    rm -f "${dest_dir}/${filename}"
}

# ──────────────────── Pre-flight Checks ────────────────────
preflight() {
    check_root
    for cmd in wget tar git make gcc gzip libxslt-devel libxml2 libxml2-devel gd gd-devel perl perl-devel perl-ExtUtils-Embed; do
        command -v "$cmd" &>/dev/null || die "Required command '${cmd}' not found. Please install it first."
    done
    log "All pre-flight checks passed."
}

# ──────────────────── Step 1: Stop & Backup ────────────────────
stop_and_backup() {
    log "Stopping nginx (if running)..."
    systemctl stop nginx 2>/dev/null || warn "nginx was not running."

    if -d "${NGINX_CONF_DIR}"; then
        log "Backing up ${NGINX_CONF_DIR} → ${BACKUP_DIR}/nginx-backup.tar.gz"
        tar -czf "${BACKUP_DIR}/nginx-backup.tar.gz" "${NGINX_CONF_DIR}"
        log "Moving old config to ${OLD_NGINX_BACKUP}..."
        mkdir -p "${OLD_NGINX_BACKUP}"
        mv "${NGINX_CONF_DIR}" "${OLD_NGINX_BACKUP}/"
    else
        warn "No existing nginx config at ${NGINX_CONF_DIR} — skipping backup."
    fi

    -f "${SYSTEMD_UNIT}" && rm -f "${SYSTEMD_UNIT}"
}

# ──────────────────── Step 2: Download Sources ────────────────────
download_sources() {
    log "Preparing build directory: ${BUILD_DIR}"
    mkdir -p "${BUILD_DIR}"

    download_and_extract "${NGINX_URL}"   "${BUILD_DIR}" "NGINX ${NGINX_VERSION}"
    download_and_extract "${PCRE2_URL}"   "${BUILD_DIR}" "PCRE2 ${PCRE2_VERSION}"
    download_and_extract "${ZLIB_URL}"    "${BUILD_DIR}" "zlib ${ZLIB_VERSION}"
    download_and_extract "${OPENSSL_URL}" "${BUILD_DIR}" "OpenSSL ${OPENSSL_VERSION}"

    if ! -d "${BUILD_DIR}/headers-more-nginx-module"; then
        log "Cloning headers-more-nginx-module..."
        git clone --depth 1 "${HEADERS_MORE_REPO}" "${BUILD_DIR}/headers-more-nginx-module" \
            || die "Failed to clone headers-more-nginx-module."
    else
        log "headers-more-nginx-module already exists — pulling latest..."
        git -C "${BUILD_DIR}/headers-more-nginx-module" pull --ff-only || true
    fi
    if ! -d "${BUILD_DIR}/ngx_http_geoip2_module"; then
	    log "Cloning ngx-http-geoip2-module..."
	    git clone --depth 1 "${GEOIP2}" "${BUILD_DIR}/ngx_http_geoip2_module" \
		    || die "Failed to clone ngx-http-geoip2-module."
    else
	 log "ngx-http-geoip2-module already exists - pulling latest..."
	 git -C "${BUILD_DIR}/ngx_http_geoip2_module" pull -ff-only || true
    fi
}

# ──────────────────── Step 3: Compile & Install ────────────────────
compile_and_install() {
    local src_dir="${BUILD_DIR}/nginx-${NGINX_VERSION}"
    -d "${src_dir}" || die "NGINX source directory not found: ${src_dir}"

    # Install man page
    log "Installing NGINX man page..."
    cp "${src_dir}/man/nginx.8" /usr/share/man/man8/
    gzip -f /usr/share/man/man8/nginx.8

    cd "${src_dir}"
    log "Running configure..."
    ./configure \
        --prefix="${NGINX_CONF_DIR}" \
        --sbin-path=/usr/sbin/nginx \
        --modules-path="${MODULES_DIR}" \
        --conf-path="${NGINX_CONF_DIR}/nginx.conf" \
        --error-log-path="${NGINX_LOG_DIR}/error.log" \
        --pid-path=/var/run/nginx.pid \
        --lock-path=/var/run/nginx.lock \
        --user=nginx \
        --group=nginx \
        --build="${BUILD_LABEL}" \
        --builddir="nginx-${NGINX_VERSION}" \
        --with-select_module \
        --with-poll_module \
        --with-threads \
        --with-file-aio \
        --with-http_ssl_module \
        --with-http_v2_module \
        --with-http_realip_module \
        --with-http_addition_module \
        --with-http_xslt_module=dynamic \
        --with-http_image_filter_module=dynamic \
        --with-http_sub_module \
        --with-http_dav_module \
        --with-http_flv_module \
        --with-http_mp4_module \
        --with-http_gunzip_module \
        --with-http_gzip_static_module \
        --with-http_auth_request_module \
        --with-http_random_index_module \
        --with-http_secure_link_module \
        --with-http_degradation_module \
        --with-http_slice_module \
        --with-http_stub_status_module \
        --http-log-path="${NGINX_LOG_DIR}/access.log" \
        --http-client-body-temp-path="${NGINX_CACHE_DIR}/client_temp" \
        --http-proxy-temp-path="${NGINX_CACHE_DIR}/proxy_temp" \
        --http-fastcgi-temp-path="${NGINX_CACHE_DIR}/fastcgi_temp" \
        --http-uwsgi-temp-path="${NGINX_CACHE_DIR}/uwsgi_temp" \
        --http-scgi-temp-path="${NGINX_CACHE_DIR}/scgi_temp" \
        --with-mail=dynamic \
        --with-mail_ssl_module \
        --with-stream \
        --with-stream_ssl_module \
        --with-stream_realip_module \
        --with-stream_ssl_preread_module \
        --with-compat \
        --with-pcre="../pcre2-${PCRE2_VERSION}" \
        --with-pcre-jit \
        --with-zlib="../zlib-${ZLIB_VERSION}" \
        --with-openssl="../openssl-${OPENSSL_VERSION}" \
        --with-openssl-opt=no-nextprotoneg \
        --with-debug \
        --add-module="${BUILD_DIR}/headers-more-nginx-module" \
	--add-module="${BUILD_DIR}/ngx_http_geoip2_module" \
        || die "Configure failed."

    log "Compiling with ${MAKE_JOBS} parallel jobs..."
    make -j"${MAKE_JOBS}" || die "make failed."
    make install              || die "make install failed."
    log "NGINX compiled and installed successfully."
}

# ──────────────────── Step 4: Post-install Setup ────────────────────
post_install() {
    # Symlink modules
    if ! -L "${NGINX_CONF_DIR}/modules"; then
        ln -s "${MODULES_DIR}" "${NGINX_CONF_DIR}/modules"
        log "Symlinked modules directory."
    fi

    # Print version info
    nginx -V 2>&1 | head -5

    # Create cache directories
    mkdir -p "${NGINX_CACHE_DIR}/client_temp"

    # Create nginx system user (if it doesn't exist)
    if ! id nginx &>/dev/null; then
        useradd --system --home "${NGINX_CACHE_DIR}" --shell /sbin/nologin \
                --comment "nginx user" --user-group nginx
        log "Created nginx system user."
    else
        log "nginx user already exists — skipping creation."
    fi

    # Verify config
    nginx -t || die "NGINX configuration test failed!"

    # Create systemd unit file
    log "Creating systemd service unit..."
    cat > "${SYSTEMD_UNIT}" <<'EOF'
[Unit]
Description=nginx - high performance web server
Documentation=https://nginx.org/en/docs/
After=network-online.target remote-fs.target nss-lookup.target
Wants=network-online.target

[Service]
Type=forking
PIDFile=/var/run/nginx.pid
ExecStartPre=/usr/sbin/nginx -t -c /etc/nginx/nginx.conf
ExecStart=/usr/sbin/nginx -c /etc/nginx/nginx.conf
ExecReload=/bin/kill -s HUP $MAINPID
ExecStop=/bin/kill -s TERM $MAINPID

[Install]
WantedBy=multi-user.target
EOF

    systemctl daemon-reload

    # Restore previous config if available
    if -d "${OLD_NGINX_BACKUP}/nginx/snippets"; then
        cp -r "${OLD_NGINX_BACKUP}/nginx/snippets" "${NGINX_CONF_DIR}/"
        log "Restored snippets from previous installation."
    fi
    if -f "${OLD_NGINX_BACKUP}/nginx/nginx.conf"; then
        cp "${OLD_NGINX_BACKUP}/nginx/nginx.conf" "${NGINX_CONF_DIR}/nginx.conf"
        log "Restored nginx.conf from previous installation."
    fi

    # Start & enable
    systemctl start nginx  || die "Failed to start nginx."
    systemctl enable nginx || die "Failed to enable nginx."
    log "NGINX is running and enabled on boot."
}

# ──────────────────── Main ────────────────────
main() {
    log "=== NGINX ${NGINX_VERSION} Source Build ==="
    preflight
    #stop_and_backup
    download_sources
    compile_and_install
    post_install
    log "=== Build complete! ==="
    nginx -V
}

main "$@"

```

# Libmaxminddb configure from source
```bash
./configure
make
make check
sudo make install
sudo ldconfig

sudo sh -c "echo /usr/local/lib  >> /etc/ld.so.conf.d/local.conf"
ldconfig
```
