
# Install WildFly as Systemd Service

Automated installation of WildFly Application Server as a systemd service on Linux.

## Prerequisites
- Ubuntu/Debian-based system
- `sudo` privileges
- Internet access (for downloading dependencies)

## Installation

### 1. Create <mark style="background: #FFB8EBA6;">Installation</mark> Script
Save as `install-wildfly-systemd.md`:

```bash
#!/bin/bash
# WildFly systemd installer
# Version: 1.0
# Usage: Run with sudo

# Configuration
WILDFLY_VERSION=26.1.3
INSTALL_DIR=/opt
WILDFLY_USER=wildfly
WILDFLY_GROUP=wildfly
WILDFLY_SERVICE=wildfly

# Install dependencies
apt-get update
apt-get install -y openjdk-11-jdk-headless unzip

# Create service account
groupadd -r $WILDFLY_GROUP
useradd -r -g $WILDFLY_GROUP -s /sbin/nologin $WILDFLY_USER

# Install WildFly
cd /tmp
wget https://github.com/wildfly/wildfly/releases/download/$WILDFLY_VERSION.Final/wildfly-$WILDFLY_VERSION.Final.zip
unzip wildfly-$WILDFLY_VERSION.Final.zip -d $INSTALL_DIR
ln -s $INSTALL_DIR/wildfly-$WILDFLY_VERSION.Final $INSTALL_DIR/wildfly

# Configure environment
mkdir -p /var/{log,run}/wildfly
chown -R $WILDFLY_USER:$WILDFLY_GROUP $INSTALL_DIR/wildfly* /var/{log,run}/wildfly

# Create systemd service
cat > /etc/systemd/system/$WILDFLY_SERVICE.service <<EOL
[Unit]
Description=WildFly Application Server
After=network.target

[Service]
Type=simple
User=$WILDFLY_USER
Group=$WILDFLY_GROUP
ExecStart=$INSTALL_DIR/wildfly/bin/standalone.sh -b=0.0.0.0 -bmanagement=0.0.0.0
TimeoutStartSec=600
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
EOL

# Enable service
systemctl daemon-reload
systemctl enable --now $WILDFLY_SERVICE
```

### 2. Execute Installation
```bash
chmod +x install-wildfly-systemd.md
sudo ./install-wildfly-systemd.md
```

## Post-Installation

### Verify Service Status
```bash
systemctl status wildfly
```

### Check Logs
```bash
journalctl -u wildfly -f
```

### Access Admin Console
1. Create admin user:
```bash
/opt/wildfly/bin/add-user.sh
```
2. Access: `http://server-ip:9990`

## Configuration

### Service File Options
File: `/etc/systemd/system/wildfly.service`

Common modifications:
```ini
# Add JVM options
Environment="JAVA_OPTS=-Xms2G -Xmx4G"

# Change bind address
ExecStart=/opt/wildfly/bin/standalone.sh -b=127.0.0.1 -bmanagement=127.0.0.1
```

### WildFly Configuration
Main configuration file:  
`/opt/wildfly/standalone/configuration/standalone.xml`

## Troubleshooting

| Issue                  | Solution                          |
|------------------------|-----------------------------------|
| Port 8080/9990 in use  | Stop conflicting services         |
| Permission denied      | Verify `/var/log|run/wildfly` owner |
| Java version mismatch  | Install OpenJDK 11                |
| Service fails to start | Check `journalctl -u wildfly`     |

## Notes
- Runs under dedicated `wildfly` user (non-login)
- Automatic restarts on failure
- Logs rotate via journald
- Default ports: 8080 (HTTP), 9990 (Admin)
- Secure management interface after installation

> **Security Recommendation**  
> Configure firewall to restrict access to management ports (9990/9993)
