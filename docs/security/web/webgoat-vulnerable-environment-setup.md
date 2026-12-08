# Webgoat Vulnerable Environment Setup

### user creation
```bash
useradd -m  -s /sbin/nologin -c "WebGoat User for WebGoat Vulnerable Application" webgoat
```

### Standalone Jar download
```bash
wget https://github.com/WebGoat/WebGoat/releases/download/v2025.3/webgoat-2025.3.jar
```

### docker command
```bash
docker run -d -p 0.0.0.0:8080:8080 -p 0.0.0.0:9090:9090 -e TZ=Europe/Amsterdam webgoat/webgoat

```
