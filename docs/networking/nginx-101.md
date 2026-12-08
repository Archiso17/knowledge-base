# NGINX Mastery: Zero to Production Grade

> A complete hands-on course for learning NGINX from beginner level to enterprise-grade production deployments.

---

# Table of Contents

1. Introduction to NGINX
    
2. Understanding Web Servers
    
3. NGINX Architecture
    
4. Installing NGINX
    
5. NGINX Directory Structure
    
6. Understanding nginx.conf
    
7. Configuration Contexts
    
8. Basic HTTP Server
    
9. Static File Hosting
    
10. Virtual Hosts / Server Blocks
    
11. Reverse Proxy
    
12. Load Balancing
    
13. Upstream Servers
    
14. Proxy Headers
    
15. Caching
    
16. Compression
    
17. URL Rewrites
    
18. Redirects
    
19. Location Matching
    
20. Variables
    
21. Logging
    
22. Monitoring and Metrics
    
23. TLS / SSL / HTTPS
    
24. HTTP/2 and HTTP/3
    
25. Authentication
    
26. Access Control
    
27. Rate Limiting
    
28. Security Hardening
    
29. WAF Concepts
    
30. NGINX with Docker
    
31. NGINX with Kubernetes
    
32. NGINX Ingress Controller
    
33. NGINX with Node.js
    
34. NGINX with Java / WildFly / Tomcat
    
35. NGINX with PHP-FPM
    
36. NGINX with Python
    
37. NGINX as API Gateway
    
38. Streaming
    
39. WebSockets
    
40. gRPC Proxying
    
41. File Upload Optimization
    
42. Performance Tuning
    
43. Kernel & OS Optimization
    
44. High Availability
    
45. Backup Strategies
    
46. Zero Downtime Deployment
    
47. CI/CD Integration
    
48. Observability
    
49. Troubleshooting
    
50. Debugging
    
51. Production Best Practices
    
52. Real World Architectures
    
53. Enterprise Deployment Patterns
    
54. Security Checklists
    
55. Configuration Templates
    
56. Interview Questions
    
57. Labs and Exercises
    
58. Final Production Blueprint
    

---

# 1. Introduction to NGINX

## What is NGINX?

NGINX is:

- A web server
    
- A reverse proxy server
    
- A load balancer
    
- A caching server
    
- An API gateway
    
- A streaming proxy
    
- A mail proxy server
    

NGINX is designed for:

- High performance
    
- Low memory usage
    
- Massive concurrency
    
- Scalability
    
- Reliability
    

---

## Common Use Cases

### Web Server

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/html;
    index index.html;
}
```

### Reverse Proxy

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3000;
    }
}
```

### Load Balancer

```nginx
upstream backend {
    server 10.0.0.10;
    server 10.0.0.11;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
    }
}
```

---

# 2. Understanding Web Servers

## Client-Server Model

```text
Browser --> Web Server --> Application --> Database
```

## HTTP Request Lifecycle

1. Client sends request
    
2. DNS resolution happens
    
3. TCP connection established
    
4. HTTP request sent
    
5. NGINX processes request
    
6. Response generated
    
7. Response returned to client
    

---

# 3. NGINX Architecture

## Master and Worker Processes

```text
Master Process
 ├── Worker Process 1
 ├── Worker Process 2
 ├── Worker Process 3
 └── Worker Process 4
```

## Event Driven Architecture

NGINX uses:

- Non-blocking I/O
    
- Asynchronous processing
    
- Event loop
    
- Epoll (Linux)
    
- Kqueue (BSD)
    

---

## Process Responsibilities

### Master Process

- Reads configuration
    
- Manages workers
    
- Reloads configuration
    
- Handles signals
    

### Worker Process

- Handles connections
    
- Processes requests
    
- Serves content
    

---

# 4. Installing NGINX

## Ubuntu

```bash
sudo apt update
sudo apt install nginx -y
```

## AlmaLinux / RHEL

```bash
sudo dnf install nginx -y
```

## Start NGINX

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

## Verify

```bash
nginx -v
systemctl status nginx
curl localhost
```

---

# 5. NGINX Directory Structure

## Common Paths

|Path|Purpose|
|---|---|
|/etc/nginx|Main config directory|
|/etc/nginx/nginx.conf|Main configuration|
|/etc/nginx/conf.d|Additional configs|
|/etc/nginx/sites-available|Site configs|
|/etc/nginx/sites-enabled|Enabled sites|
|/var/log/nginx|Log files|
|/usr/share/nginx/html|Default web root|

---

# 6. Understanding nginx.conf

## Basic Structure

```nginx
user nginx;
worker_processes auto;

error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include mime.types;
    default_type application/octet-stream;

    sendfile on;
    keepalive_timeout 65;

    include /etc/nginx/conf.d/*.conf;
}
```

---

# 7. Configuration Contexts

## Main Context

Global directives.

```nginx
worker_processes auto;
```

## Events Context

Connection processing settings.

```nginx
events {
    worker_connections 2048;
}
```

## HTTP Context

HTTP related configuration.

```nginx
http {
}
```

## Server Context

Virtual host configuration.

```nginx
server {
}
```

## Location Context

URI matching.

```nginx
location / {
}
```

---

# 8. Basic HTTP Server

```nginx
server {
    listen 80;
    server_name myapp.local;

    root /var/www/myapp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

---

# 9. Static File Hosting

## Serving HTML

```nginx
server {
    listen 80;
    root /var/www/site;

    location / {
        index index.html;
    }
}
```

## Serving Downloads

```nginx
location /downloads/ {
    autoindex on;
}
```

---

# 10. Virtual Hosts / Server Blocks

## Multiple Websites

```nginx
server {
    listen 80;
    server_name site1.com;
    root /var/www/site1;
}

server {
    listen 80;
    server_name site2.com;
    root /var/www/site2;
}
```

---

# 11. Reverse Proxy

## Basic Reverse Proxy

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
}
```

## Preserve Headers

```nginx
location / {
    proxy_pass http://backend;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

---

# 12. Load Balancing

## Round Robin

```nginx
upstream app {
    server 10.0.0.10;
    server 10.0.0.11;
}
```

## Least Connections

```nginx
upstream app {
    least_conn;

    server 10.0.0.10;
    server 10.0.0.11;
}
```

## IP Hash

```nginx
upstream app {
    ip_hash;

    server 10.0.0.10;
    server 10.0.0.11;
}
```

---

# 13. Upstream Servers

## Health Parameters

```nginx
upstream backend {
    server 10.0.0.10 max_fails=3 fail_timeout=30s;
    server 10.0.0.11 backup;
}
```

---

# 14. Proxy Headers

## Important Headers

|Header|Purpose|
|---|---|
|Host|Original host|
|X-Real-IP|Client IP|
|X-Forwarded-For|Proxy chain|
|X-Forwarded-Proto|HTTP/HTTPS|

---

# 15. Caching

## Proxy Cache

```nginx
proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=mycache:10m inactive=60m;

server {
    location / {
        proxy_cache mycache;
        proxy_pass http://backend;
    }
}
```

---

# 16. Compression

## Gzip

```nginx
gzip on;
gzip_comp_level 5;
gzip_min_length 1024;
gzip_types text/plain text/css application/json application/javascript;
```

## Brotli

```nginx
brotli on;
brotli_comp_level 5;
```

---

# 17. URL Rewrites

## Rewrite Example

```nginx
rewrite ^/old/(.*)$ /new/$1 permanent;
```

---

# 18. Redirects

## HTTP to HTTPS

```nginx
server {
    listen 80;
    server_name example.com;

    return 301 https://$host$request_uri;
}
```

---

# 19. Location Matching

## Prefix Match

```nginx
location /images/ {
}
```

## Exact Match

```nginx
location = /robots.txt {
}
```

## Regex Match

```nginx
location ~ \.php$ {
}
```

## Priority Order

1. Exact Match
    
2. Prefix Match
    
3. Regex Match
    
4. Default Prefix
    

---

# 20. Variables

## Common Variables

|Variable|Description|
|---|---|
|$host|Host header|
|$uri|URI|
|$request_uri|Full request URI|
|$remote_addr|Client IP|
|$request_method|HTTP method|
|$scheme|HTTP or HTTPS|

---

# 21. Logging

## Access Logs

```nginx
access_log /var/log/nginx/access.log;
```

## Error Logs

```nginx
error_log /var/log/nginx/error.log warn;
```

## Custom Log Format

```nginx
log_format main '$remote_addr - $remote_user [$time_local] '
                '"$request" $status $body_bytes_sent '
                '"$http_referer" "$http_user_agent"';
```

---

# 22. Monitoring and Metrics

## Stub Status

```nginx
location /nginx_status {
    stub_status;
    allow 127.0.0.1;
    deny all;
}
```

---

# 23. TLS / SSL / HTTPS

## Self Signed Certificate

```bash
openssl req -x509 -nodes -days 365 \
-newkey rsa:2048 \
-keyout server.key \
-out server.crt
```

## HTTPS Server

```nginx
server {
    listen 443 ssl;

    ssl_certificate /etc/nginx/ssl/server.crt;
    ssl_certificate_key /etc/nginx/ssl/server.key;
}
```

---

# 24. HTTP/2 and HTTP/3

## HTTP/2

```nginx
listen 443 ssl http2;
```

## HTTP/3

```nginx
listen 443 quic reuseport;
```

---

# 25. Authentication

## Basic Authentication

```bash
htpasswd -c /etc/nginx/.htpasswd admin
```

```nginx
location /admin {
    auth_basic "Restricted";
    auth_basic_user_file /etc/nginx/.htpasswd;
}
```

---

# 26. Access Control

## Allow/Deny

```nginx
location /internal {
    allow 10.0.0.0/24;
    deny all;
}
```

---

# 27. Rate Limiting

## Limit Requests

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location /api/ {
        limit_req zone=api burst=20 nodelay;
    }
}
```

---

# 28. Security Hardening

## Hide Version

```nginx
server_tokens off;
```

## Security Headers

```nginx
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
add_header Referrer-Policy strict-origin;
```

---

# 29. WAF Concepts

## ModSecurity

```nginx
modsecurity on;
modsecurity_rules_file /etc/nginx/modsec/main.conf;
```

---

# 30. NGINX with Docker

## Dockerfile

```dockerfile
FROM nginx:latest
COPY . /usr/share/nginx/html
```

## Run Container

```bash
docker run -d -p 80:80 nginx
```

---

# 31. NGINX with Kubernetes

## Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
```

---

# 32. NGINX Ingress Controller

## Ingress Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  rules:
  - host: app.example.com
```

---

# 33. NGINX with Node.js

## Next.js Reverse Proxy

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://127.0.0.1:3000;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection upgrade;
    }
}
```

---

# 34. NGINX with Java / WildFly / Tomcat

## WildFly Reverse Proxy

```nginx
upstream wildfly {
    server 127.0.0.1:8080;
}

server {
    location / {
        proxy_pass http://wildfly;
    }
}
```

---

# 35. NGINX with PHP-FPM

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

---

# 36. NGINX with Python

## Gunicorn

```nginx
location / {
    proxy_pass http://127.0.0.1:8000;
}
```

---

# 37. NGINX as API Gateway

## API Routing

```nginx
location /users {
    proxy_pass http://users-service;
}

location /payments {
    proxy_pass http://payments-service;
}
```

---

# 38. Streaming

## RTMP

```nginx
rtmp {
    server {
        listen 1935;

        application live {
            live on;
        }
    }
}
```

---

# 39. WebSockets

```nginx
location /socket {
    proxy_pass http://backend;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

---

# 40. gRPC Proxying

```nginx
location / {
    grpc_pass grpc://backend:50051;
}
```

---

# 41. File Upload Optimization

```nginx
client_max_body_size 100M;
client_body_timeout 60s;
```

---

# 42. Performance Tuning

## Worker Tuning

```nginx
worker_processes auto;
worker_rlimit_nofile 200000;
```

## Events Tuning

```nginx
events {
    worker_connections 8192;
    multi_accept on;
}
```

## Sendfile

```nginx
sendfile on;
tcp_nopush on;
tcp_nodelay on;
```

---

# 43. Kernel & OS Optimization

## sysctl.conf

```bash
net.core.somaxconn = 65535
net.ipv4.tcp_tw_reuse = 1
fs.file-max = 2097152
```

---

# 44. High Availability

## Active Passive Architecture

```text
Client
   |
VIP / Load Balancer
   |
+----------------+
|                |
NGINX-A      NGINX-B
Primary      Secondary
```

---

# 45. Backup Strategies

## Backup Configurations

```bash
tar czf nginx-backup.tar.gz /etc/nginx
```

---

# 46. Zero Downtime Deployment

## Reload Configuration

```bash
nginx -t
systemctl reload nginx
```

---

# 47. CI/CD Integration

## Jenkins Example

```groovy
stage('Reload NGINX') {
    steps {
        sh 'nginx -t'
        sh 'systemctl reload nginx'
    }
}
```

---

# 48. Observability

## Prometheus Exporter

```text
NGINX --> Exporter --> Prometheus --> Grafana
```

---

# 49. Troubleshooting

## Test Configuration

```bash
nginx -t
```

## Show Full Config

```bash
nginx -T
```

## Check Ports

```bash
ss -tulpn
```

---

# 50. Debugging

## Enable Debug Logs

```nginx
error_log /var/log/nginx/error.log debug;
```

---

# 51. Production Best Practices

## Recommendations

- Use HTTPS everywhere
    
- Enable gzip/brotli
    
- Configure rate limiting
    
- Hide server tokens
    
- Use monitoring
    
- Use centralized logging
    
- Use health checks
    
- Use backup upstreams
    
- Test configs before reload
    

---

# 52. Real World Architectures

## Single Server

```text
Internet --> NGINX --> Application
```

## Multi Tier

```text
Internet --> CDN --> Load Balancer --> NGINX --> App --> DB
```

## Kubernetes

```text
Internet --> Ingress --> Services --> Pods
```

---

# 53. Enterprise Deployment Patterns

## Blue Green Deployment

```text
Blue Environment
Green Environment
Traffic Switch
```

## Canary Deployment

```nginx
split_clients "$request_id" $variant {
    90% stable;
    10% canary;
}
```

---

# 54. Security Checklists

## Checklist

- Disable weak ciphers
    
- Enforce TLS 1.2+
    
- Enable HSTS
    
- Use CSP headers
    
- Disable unnecessary modules
    
- Limit request body size
    
- Restrict admin paths
    
- Rotate logs
    
- Use fail2ban
    
- Use WAF
    

---

# 55. Configuration Templates

## Production Reverse Proxy

```nginx
worker_processes auto;

error_log /var/log/nginx/error.log warn;

worker_rlimit_nofile 200000;

events {
    worker_connections 8192;
    multi_accept on;
}

http {
    include mime.types;

    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;

    keepalive_timeout 65;
    types_hash_max_size 4096;

    server_tokens off;

    gzip on;
    gzip_comp_level 5;

    upstream app {
        least_conn;

        server 10.0.0.10:3000;
        server 10.0.0.11:3000;
    }

    server {
        listen 443 ssl http2;
        server_name example.com;

        ssl_certificate /etc/nginx/ssl/server.crt;
        ssl_certificate_key /etc/nginx/ssl/server.key;

        add_header X-Frame-Options SAMEORIGIN;
        add_header X-Content-Type-Options nosniff;

        location / {
            proxy_pass http://app;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
```

---

# 56. Interview Questions

## Beginner

- What is NGINX?
    
- Difference between Apache and NGINX?
    
- What is reverse proxy?
    
- What is load balancing?
    

## Intermediate

- Explain location matching order
    
- Difference between root and alias
    
- Explain proxy buffering
    
- Explain keepalive
    

## Advanced

- How does NGINX event model work?
    
- How would you tune NGINX for 100k connections?
    
- How do you debug upstream timeout issues?
    
- How do you deploy NGINX in Kubernetes?
    

---

# 57. Labs and Exercises

## Lab 1

Install NGINX and host static HTML.

## Lab 2

Configure reverse proxy for Node.js.

## Lab 3

Configure HTTPS.

## Lab 4

Configure load balancing.

## Lab 5

Implement rate limiting.

## Lab 6

Enable caching.

## Lab 7

Deploy with Docker.

## Lab 8

Deploy in Kubernetes.

---

# 58. Final Production Blueprint

## Architecture

```text
Internet
   |
CDN / WAF
   |
Load Balancer
   |
NGINX Reverse Proxy Layer
   |
Application Servers
   |
Database Layer
```

## Production Features

- TLS termination
    
- HTTP/2 enabled
    
- Brotli enabled
    
- Reverse proxy
    
- Health checks
    
- Centralized logs
    
- Metrics and monitoring
    
- Rate limiting
    
- WAF integration
    
- Automated deployment
    
- Backup strategy
    
- HA architecture
    

---

# Appendix A: Useful Commands

## Start

```bash
systemctl start nginx
```

## Stop

```bash
systemctl stop nginx
```

## Reload

```bash
systemctl reload nginx
```

## Restart

```bash
systemctl restart nginx
```

## Validate

```bash
nginx -t
```

## Show Version

```bash
nginx -v
```

---

# Appendix B: Important Directives

|Directive|Purpose|
|---|---|
|listen|Port binding|
|server_name|Domain matching|
|root|Document root|
|location|URI matching|
|proxy_pass|Reverse proxy|
|return|Redirects|
|rewrite|URL rewriting|
|access_log|Logging|
|error_log|Error logging|
|upstream|Backend pool|

---

# Appendix C: Common Errors

|Error|Meaning|
|---|---|
|400|Bad request|
|403|Forbidden|
|404|Not found|
|413|Payload too large|
|502|Bad gateway|
|503|Service unavailable|
|504|Gateway timeout|

---

# Appendix D: Learning Path

## Beginner

- Installation
    
- Static hosting
    
- Reverse proxy
    
- Logging
    
- HTTPS
    

## Intermediate

- Load balancing
    
- Caching
    
- Rate limiting
    
- Docker
    
- Security
    

## Advanced

- Kubernetes
    
- Performance tuning
    
- High availability
    
- API gateway
    
- Enterprise deployments
    

---

# Conclusion

You now have a roadmap to master NGINX from:

- Basic web server concepts
    
- Reverse proxy architecture
    
- Production optimization
    
- Security hardening
    
- Container orchestration
    
- Enterprise deployment patterns
    

Continue practicing by building:

- Reverse proxy environments
    
- Multi-tier applications
    
- Kubernetes ingress setups
    
- CI/CD integrated deployments
    
- High availability infrastructures
