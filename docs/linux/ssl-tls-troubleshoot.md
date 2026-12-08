# SSL   TLS Troubleshoot

#Verify-certificate-validation
```bash
openssl crl2pkcs7 -nocrl -certfile chained.pem | openssl pkcs7 -print_certs -text -noout
```
