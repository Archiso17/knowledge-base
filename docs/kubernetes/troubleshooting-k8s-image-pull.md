# Troubleshooting K8s Image Pull

```text
Failed to pull image "harbor.k8s.local/frontend-projectv1/nginx@sha256:f7f99b4334c4ae43bf286e6f53bc4c252f84b1fa5068b200992c626d8f36800b": failed to pull and unpack image "harbor.k8s.local/frontend-projectv1/nginx@sha256:f7f99b4334c4ae43bf286e6f53bc4c252f84b1fa5068b200992c626d8f36800b": failed to resolve reference "harbor.k8s.local/frontend-projectv1/nginx@sha256:f7f99b4334c4ae43bf286e6f53bc4c252f84b1fa5068b200992c626d8f36800b": failed to do request: Head "https://harbor.k8s.local/v2/frontend-projectv1/nginx/manifests/sha256:f7f99b4334c4ae43bf286e6f53bc4c252f84b1fa5068b200992c626d8f36800b": dial tcp: lookup harbor.k8s.local: Temporary failure in name resolution
```

![Pasted image 20250227154949](../assets/pasted-image-20250227154949.png)

troubleshoot:

```bash
echo "<HARBOR_IP> harbor.k8s.local" | sudo tee -a /etc/hosts
```

`nslookup harbor.k8s.local`
`curl -v https://harbor.k8s.local -k` 

curl -I -k -u "<USERNAME>:<PASSWORD>" https://harbor.k8s.local/v2/
getting -> 200

curl https://harbor.k8s.local/ --cacert /etc/docker/certs.d/ca.crt
