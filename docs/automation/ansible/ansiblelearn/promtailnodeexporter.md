# Promtailnodeexporter

!!! tip "📝 Author"

	 **your-username** — [your-username.github.io](https://your-username.github.io)  
	 Created Date: **2025-06-19** <br>
	 Updated Date: Thursday 19th June 2025 14:56:40  
	 DevSecOps Engineer | System Engineer | Cyber Security Analyst | Network Engineer
# Promtailnodeexporter

This Ansible playbook provisions and configures **Promtail** and **Node Exporter** on UAT nodes (`uat_logs_metrics` group) for log aggregation and metrics collection. It generates a Promtail config file dynamically based on the target host and deploys all required binaries, service files, and scripts.

---

## 📁 Files & Structure

Ensure the following files exist before running the playbook:

```

/opt/Automation/AnsibleTransferFiles/
├── promtail/
│   ├── promtail-linux-amd64              # Promtail binary
│   ├── promtail\_service.sh               # Promtail run/start script
│   └── promtail.service                  # systemd service for Promtail
└── nodeexporter/
└── node\_exporter.service             # systemd service for Node Exporter

````

---

## ⚙️ What This Playbook Does

1. **Generates a dynamic Promtail configuration file** (`promtail-local-config.yaml`) with paths for:
   - Nginx access logs
   - Nginx error logs
   - WildFly logs

2. **Copies configuration and binaries**:
   - Promtail config to `/usr/local/src/promtail/`
   - Promtail binary to `/usr/local/src/promtail/`
   - Start script for Promtail
   - Systemd service unit files for Promtail and Node Exporter

3. **Systemd configuration**:
   - Reloads the daemon
   - Stops both services if already running
   - Starts both services
   - Enables both services to run on boot

---

## 🚀 How to Run the Playbook

Make sure you have a valid inventory file with the group `uat_logs_metrics`.

```bash
ansible-playbook -i inventory promtailnodeexporter.yml
````

---

## 🔍 Example Promtail Config (Generated)

```yaml
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://192.168.150.254:3100/loki/api/v1/push

scrape_configs:
  - job_name: <ansible_host>_nginx
    static_configs:
      - targets: [localhost]
        labels:
          job: <ansible_host>_accesslogs
          __path__: /var/log/nginx/access.log
      - targets: [localhost]
        labels:
          job: <ansible_host>_errorlogs
          __path__: /var/log/nginx/error.log
      - targets: [localhost]
        labels:
          job: <ansible_host>_wildflylogs
          __path__: /opt/wildfly/standalone/log/server.log
```
---

## 🛠️ Services Installed

| Service                 | Description                          | Systemd Path                                |
| ----------------------- | ------------------------------------ | ------------------------------------------- |
| `promtail.service`      | Log collector for Loki (Grafana)     | `/etc/systemd/system/promtail.service`      |
| `node_exporter.service` | System metrics exporter (Prometheus) | `/etc/systemd/system/node_exporter.service` |

---

## 🔄 Post-Deployment

You can verify service statuses:

```bash
systemctl status promtail.service
systemctl status node_exporter.service
```

Logs can be viewed using:

```bash
journalctl -u promtail.service
journalctl -u node_exporter.service
```

---

## 🧾 Notes

* Ensure the Loki server (`192.168.150.254:3100`) is accessible from UAT nodes.
* Promtail configuration dynamically uses `ansible_host` for job naming.
* Customize paths if your environment differs.

---
