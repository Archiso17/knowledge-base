# Nginx From Source In Alpine

```bash
NGINX_VERSION=1.22.0

PCRE_VERSION=8.45

ZLIB_VERSION=1.2.11

OPENSSL_VERSION=1.1.0f
```

```bash
 wget https://nginx.org/download/nginx-$NGINX_VERSION.tar.gz \
    && tar -xvzf nginx-$NGINX_VERSION.tar.gz \
    && rm nginx-$NGINX_VERSION.tar.gz \
    && wget https://ftp.exim.org/pub/pcre/pcre-$PCRE_VERSION.tar.gz \
    && tar -xvzf pcre-$PCRE_VERSION.tar.gz \
    && rm pcre-$PCRE_VERSION.tar.gz \
    && wget https://zlib.net/fossils/zlib-$ZLIB_VERSION.tar.gz \
    && tar -xvzf zlib-$ZLIB_VERSION.tar.gz \
    && rm zlib-$ZLIB_VERSION.tar.gz \
    && wget https://www.openssl.org/source/openssl-$OPENSSL_VERSION.tar.gz \
    && tar -xvzf openssl-$OPENSSL_VERSION.tar.gz \
    && rm openssl-$OPENSSL_VERSION.tar.gz \
    && git clone https://github.com/openresty/headers-more-nginx-module.git
```

```bash
./configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib64/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --user=nginx --group=nginx --build=x86_64-alpine-linux-musl --builddir=nginx-1.22.0 --with-select_module --with-poll_module --with-threads --with-file-aio --with-http_ssl_module --with-http_realip_module --with-http_addition_module --with-http_xslt_module=dynamic --with-http_image_filter_module=dynamic --with-http_geoip_module=dynamic --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_auth_request_module --with-http_random_index_module --with-http_secure_link_module --with-http_degradation_module --with-http_slice_module --with-http_stub_status_module --http-log-path=/var/log/nginx/access.log --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --with-mail=dynamic --with-mail_ssl_module --with-stream=dynamic --with-stream_ssl_module --with-stream_realip_module --with-stream_geoip_module=dynamic --with-stream_ssl_preread_module --with-compat --with-pcre=../pcre-8.45 --with-pcre-jit --with-zlib=../zlib-1.2.11 --with-openssl=../openssl-1.1.0f --with-openssl-opt=no-nextprotoneg --with-debug --add-module=/opt/nginx/headers-more-nginx-module 
```

*Error while running make
![Pasted image 20250110011603](../assets/pasted-image-20250110011603.png)

```bash
nginx version: nginx/1.22.0
built by gcc 11.2.1 20220219 (Alpine 11.2.1_git20220219) 
built with OpenSSL 1.1.1o  3 May 2022 (running with OpenSSL 1.1.1q  5 Jul 2022)
TLS SNI support enabled
configure arguments: --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --with-perl_modules_path=/usr/lib/perl5/vendor_perl --user=nginx --group=nginx --with-compat --with-file-aio --with-threads --with-http_addition_module --with-http_auth_request_module --with-http_dav_module --with-http_flv_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_mp4_module --with-http_random_index_module --with-http_realip_module --with-http_secure_link_module --with-http_slice_module --with-http_ssl_module --with-http_stub_status_module --with-http_sub_module --with-http_v2_module --with-mail --with-mail_ssl_module --with-stream --with-stream_realip_module --with-stream_ssl_module --with-stream_ssl_preread_module --with-cc-opt='-Os -fomit-frame-pointer -g' --with-ld-opt=-Wl,--as-needed,-O1,--sort-common
```
