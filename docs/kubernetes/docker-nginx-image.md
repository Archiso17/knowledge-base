# Docker Nginx Image

```Dockerfile
FROM nginx:1.22.0-alpine AS nginxbuilder

ENV NGINX_VERSION 1.22.0
ENV PCRE_VERSION 8.45
ENV ZLIB_VERSION 1.2.11
ENV OPENSSL_VERSION 1.1.1

#RUN apk update
RUN apk add --no-cache --virtual .build-deps \
  gcc \
  g++ \
  build-base \
  libc-dev \
  make \
  openssl-dev \
  pcre-dev \
  zlib-dev \
  linux-headers \
  curl \
  gnupg \
  libxslt-dev \
  gd-dev \
  geoip-dev \
  git \
  perl \
  perl-dev \
  perl-utils

#RUN mkdir -p /opt/nginx-${NGINX_VERSION}

RUN cd /opt && \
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

#compiling nginx dependencies modules
# Docker Nginx Image
RUN cd /opt/nginx-${NGINX_VERSION} \
    && ./configure --prefix=/etc/nginx \
    --sbin-path=/usr/sbin/nginx \
    --modules-path=/usr/lib/nginx/modules \
    --conf-path=/etc/nginx/nginx.conf \
    --error-log-path=/var/log/nginx/error.log \
    --http-log-path=/var/log/nginx/access.log \
    --pid-path=/var/run/nginx.pid \
    --lock-path=/var/run/nginx.lock \
    --http-client-body-temp-path=/var/cache/nginx/client_temp \
    --http-proxy-temp-path=/var/cache/nginx/proxy_temp \
    --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp \
    --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp \
    --http-scgi-temp-path=/var/cache/nginx/scgi_temp \
    --user=nginx \
    --group=nginx \
    --with-compat \
    --with-file-aio \
    --with-threads \
    --with-http_ssl_module \
    --with-http_v2_module \
    --with-http_realip_module \
    --with-http_addition_module \
    --with-http_sub_module \
    --with-http_dav_module \
    --with-http_mp4_module \
    --with-http_gunzip_module \
    --with-http_gzip_static_module \
    --with-http_auth_request_module \
    --with-http_random_index_module \
    --with-http_secure_link_module \
    --with-http_degradation_module \
    --with-http_slice_module \
    --with-http_stub_status_module \
    --with-poll_module \
    --with-mail_ssl_module \
    --with-stream_ssl_module \
    --with-stream_realip_module \
    --builddir=nginx-${NGINX_VERSION} \
    --with-select_module \
    --with-http_xslt_module=dynamic \
    --with-http_image_filter_module=dynamic \
    --with-http_geoip_module=dynamic \
    --with-mail=dynamic \
    --with-stream=dynamic \
    --with-stream_ssl_preread_module \
    --with-stream_geoip_module=dynamic \
    --with-pcre=../pcre-${PCRE_VERSION} \
    --with-pcre-jit \
    --with-zlib=../zlib-${ZLIB_VERSION} \
    --with-openssl=../openssl-${OPENSSL_VERSION} \
    --with-debug \
    --add-module=../headers-more-nginx-module \
    --with-perl_modules_path=/usr/lib/perl5/vendor_perl \
    && make && make install

# Stage 2: Create a smaller image with the above stge
FROM nginx:1.22.0-alpine

# Copy the built NGINX from the builder stage
COPY --from=nginxbuilder /usr/sbin/nginx /usr/sbin/nginx
RUN cd /etc/nginx && \
    rm -rf /etc/nginx/  && \
    cd /usr/lib/nginx/modules && \
    rm -rf /usr/lib/nginx/modules
COPY --from=nginxbuilder /etc/nginx /etc/nginx
COPY --from=nginxbuilder /usr/lib/nginx/modules /usr/lib/nginx/modules
COPY nginx.conf /etc/nginx/nginx.conf

```
