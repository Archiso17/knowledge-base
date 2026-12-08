# Key Based Authentication On Linux VM

```pwsh
ssh-keygen -t ed25519 -C "user@example.com"
```

```pwsh
ssh-copy-id -i $env:USERPROFILE\.ssh\id_ed25519.pub username@vm_ip
```

```pwsh
cat ~\.ssh\config

Host k8smaster
        HostName k8smaster.k8s.local
        User root
        IdentityFile id_ed25519

Host harbor
        HostName harbor.k8s.local
        User root
        IdentityFile id_ed25519

Host k8sworker1
        HostName k8sworker1.k8s.local
        User root
        IdentityFile id_ed25519

Host k8sworker2
        HostName k8sworker2.k8s.local
        User root
        IdentityFile id_ed25519
```
