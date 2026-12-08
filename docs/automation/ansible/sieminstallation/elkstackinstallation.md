# Elkstackinstallation

!!! tip "📝 Author"

	 **your-username** — [your-username.github.io](https://your-username.github.io)  
	 Created Date: **2025-06-19** <br>
	 Updated Date: Thursday 19th June 2025 15:01:17  
	 DevSecOps Engineer | System Engineer | Cyber Security Analyst | Network Engineer
# Elkstackinstallation

This repository contains an automated Ansible playbook to deploy and configure an ELK Stack architecture consisting of **FileBeats, Redis (KeyDB), Logstash, Elasticsearch, and Kibana**.

---

## 📐 Architecture Overview

### 🔄 Workflow:
1. **FileBeats** collects logs and sends them to **Redis**.
2. **Redis** stores logs temporarily using keys from FileBeats.
3. **Logstash** retrieves logs from Redis, parses them using Grok, and forwards them to Elasticsearch.
4. **Elasticsearch** stores and indexes logs with authentication.
5. **Kibana** visualizes and queries data from Elasticsearch.

---

### 🔧 Components

| Component       | Role                              |
|----------------|-----------------------------------|
| **FileBeats**   | Log collector and forwarder       |
| **Redis (KeyDB)** | Temporary log queue (list-based) |
| **Logstash**    | Log parser and indexer            |
| **Elasticsearch** | Log storage and search backend   |
| **Kibana**      | Visualization and dashboard tool  |

---

### 📊 ASCII Diagram

```

```
  +------------+        +--------+        +----------+         +---------------+
  | FileBeats  | -----> | Redis  | -----> | Logstash | -----> | Elasticsearch |
  +------------+        +--------+        +----------+         +---------------+
                                                                     |
                                                                     v
                                                                  +--------+
                                                                  | Kibana |
                                                                  +--------+
```

```

---

## 📁 Project Structure

```

elk-playbook/
├── inventory/
│   ├── hosts
│   └── group\_vars/
├── playbooks/
│   ├── elkstack.yaml         # Main playbook
│   └── roles/ (optional)
├── README.md

````

---

## 🚀 Deployment Steps

> Ensure all target machines have SSH access and Ansible installed on the control node.

1. **Prepare your inventory** (e.g., `inventory/hosts`):
    ```ini
    [elasticsearch]
    elasticsearch.example.com

    [kibana]
    kibana.example.com

    [filebeat]
    filebeat.example.com

    [logstash]
    logstash.example.com

    [rediskafka]
    redis.example.com

    [elkservers:children]
    elasticsearch
    kibana
    logstash
    ```

2. **Run the Playbook:**
    ```bash
    ansible-playbook -i inventory/hosts playbooks/elkstack.yaml
    ```

---

## 🛠️ Major Functionalities

- 🔧 Hostname and timezone configuration (Asia/Kathmandu)
- 📦 Package installations (`chrony`, `wget`, `curl`, etc.)
- 🐘 Java + Elasticsearch 8.17.1 setup and heap size tuning
- 🌐 Kibana + token and password configuration
- 📥 Filebeat custom service with systemd unit
- 🧱 Logstash 8.17.1 installation
- 💾 Redis (KeyDB) installation and service management
- 🔐 Local storage of credentials and tokens (via `local_action`)
- 🔥 Firewalld port configuration for essential services

---

## 🔑 Access Information (Stored Locally)

After deployment, the following credentials are stored locally:
- Elasticsearch `elastic` user password → `/tmp/elasticuserpassword`
- Kibana system password → `/tmp/kibanauserpassword`
- Kibana enrollment token → `/tmp/kibanatoken`

> These are required for the initial setup and access.

---

## 🔐 Security Notes

- Elasticsearch and Kibana are secured with passwords and tokens.
- Only required ports (`22`, `9200`) are allowed through `firewalld`.
- TLS/SSL and Kibana enrollment code setup are planned (add later if required).

---

## 📌 To-Do (Optional Enhancements)

- [ ] Configure Grok filters in Logstash
- [ ] Setup dashboards and index patterns in Kibana automatically
- [ ] Enable Filebeat module(s) for nginx, system, etc.
- [ ] Add TLS certificates for secure communication
- [ ] Add system resource monitoring

---

## 🧭 References

- [Elastic Stack Documentation](https://www.elastic.co/guide/en/elastic-stack-get-started/current/get-started-elastic-stack.html)
- [Filebeat to Redis Output](https://www.elastic.co/guide/en/beats/filebeat/current/redis-output.html)
- [Logstash Redis Input Plugin](https://www.elastic.co/guide/en/logstash/current/plugins-inputs-redis.html)
````
