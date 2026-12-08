# Recommended SSL settings

I'll help you create a self-signed SSL certificate for Nginx using OpenSSL. Here's a step-by-step guide:

1. First, create a private key:
```bash
openssl genrsa -out nginx-selfsigned.key 2048
```

2. Generate a Certificate Signing Request (CSR):
```bash
openssl req -new -key nginx-selfsigned.key -out nginx-selfsigned.csr
```
During this step, you'll need to provide information like:
- Country Name
- State/Province
- City/Locality
- Organization
- Organizational Unit
- Common Name (your domain name)
- Email Address

3. Create the self-signed certificate:
```bash
openssl x509 -req -days 365 -in nginx-selfsigned.csr -signkey nginx-selfsigned.key -out nginx-selfsigned.crt
```
This creates a certificate valid for 365 days.

4. Configure Nginx to use the certificate. Add this to your server block in your Nginx configuration:
```nginx
server {
    listen 443 ssl;
    server_name your_domain.com;

    ssl_certificate /path/to/nginx-selfsigned.crt;
    ssl_certificate_key /path/to/nginx-selfsigned.key;
    
    # Recommended SSL settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384;
    ssl_prefer_server_ciphers off;

    # ... rest of your server configuration
}
```

5. Test your Nginx configuration:
```bash
nginx -t
```

6. If the test is successful, reload Nginx:
```bash
nginx -s reload
```
