# Migration Of Centos7 To Almalinux 8

```bash
/usr/bin/rsync -avSH --exclude='.~tmp~' --delete-delay --delay-updates rsync://rsync.repo.almalinux.org/almalinux/ /opt/elevatemirror/
```
