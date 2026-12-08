# Ansible

## 🚀 Why Use Ansible?

Ansible is an open-source automation engine for:
- **Provisioning** (infrastructure setup)
- **Configuration management**
- **Application deployment**
- **Continuous delivery**
- **Security automation**

### Key Benefits:
- Agentless (uses SSH/WinRM)
- Human-readable YAML
- Idempotent (ensures the same result on repeated runs)
- Easy to learn and scale

---

## 📚 Ansible Basics

- **Inventory**: Defines hosts/groups of hosts.
- **Playbook**: YAML files that define automation logic.
- **Role**: Reusable and modular automation components.
- **Module**: The building blocks of tasks (e.g., `yum`, `apt`, `copy`).
- **Task**: A single automation action in a playbook.
- **Handler**: Tasks triggered by events (e.g., restart service).
- **Facts**: System data automatically collected.
- **Vault**: Used to encrypt sensitive data.

---

## 📁 Recommended Project Directory Structure

```bash
ansible/
├── README.md
├── ansible.cfg
├── inventory/
│   ├── dev/
│   │   ├── hosts.ini
│   │   └── group_vars/
│   │       └── all.yml
│   └── prod/
│       ├── hosts.ini
│       └── group_vars/
│           └── all.yml
├── playbooks/
│   ├── site.yml
│   └── app-deploy.yml
├── roles/
│   ├── common/
│   │   ├── tasks/
│   │   │   └── main.yml
│   │   ├── handlers/
│   │   └── templates/
│   └── nginx/
│       ├── tasks/
│       └── templates/
├── secrets/
│   └── vault.yml
├── files/
│   └── common_files.conf
└── templates/
    └── nginx.conf.j2
````

---

## 🔧 Inventory Files

Inventories define **groups of machines** and can be static or dynamic.

### Example `hosts.ini`:

```ini
[web]
web1 ansible_host=192.168.1.101
web2 ansible_host=192.168.1.102

[db]
db1 ansible_host=192.168.1.201

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

---

## 📜 Playbooks

Playbooks are YAML files defining what tasks to run on what hosts.

### Example:

```yaml
# playbooks/site.yml
- name: Provision Web Servers
  hosts: web
  become: true
  roles:
    - common
    - nginx
```

---

## 🧱 Roles

Roles allow reusable, modular configuration.

### Typical Role Structure:

```
roles/
└── nginx/
    ├── tasks/
    │   └── main.yml
    ├── templates/
    │   └── nginx.conf.j2
    ├── handlers/
    │   └── main.yml
    └── defaults/
        └── main.yml
```

### Example Task:

```yaml
# roles/nginx/tasks/main.yml
- name: Install Nginx
  apt:
    name: nginx
    state: present
```

---

## 🔐 Secrets and Vault

Encrypt sensitive data like passwords, keys, tokens using Ansible Vault.

### Create an encrypted file:

```bash
ansible-vault create secrets/vault.yml
```

### Example:

```yaml
# secrets/vault.yml
db_password: "<your-password>"
```

### Usage in Playbook:

```yaml
vars_files:
  - secrets/vault.yml
```

### Encrypt/Decrypt:

```bash
ansible-vault edit secrets/vault.yml
ansible-vault encrypt secrets/vault.yml
ansible-vault decrypt secrets/vault.yml
```

---

## 📦 Collections and Galaxy

Install reusable roles/collections:

```bash
ansible-galaxy install geerlingguy.nginx
```

Reference in playbook:

```yaml
roles:
  - geerlingguy.nginx
```

Use `requirements.yml` for dependency tracking:

```yaml
- src: geerlingguy.nginx
  version: "3.2.0"
```

Install with:

```bash
ansible-galaxy install -r requirements.yml
```

---

## 🛠️ Custom Configuration

### `ansible.cfg` example:

```ini
[defaults]
inventory = ./inventory/dev/hosts.ini
remote_user = ubuntu
roles_path = ./roles
host_key_checking = False
retry_files_enabled = False
timeout = 10
```

---

## ⚙️ Running Ansible Playbooks

Basic:

```bash
ansible-playbook playbooks/site.yml
```

With inventory:

```bash
ansible-playbook -i inventory/prod/hosts.ini playbooks/site.yml
```

With vault password:

```bash
ansible-playbook --ask-vault-pass playbooks/site.yml
```

With tags:

```bash
ansible-playbook playbooks/site.yml --tags "setup"
```

Dry run:

```bash
ansible-playbook --check --diff playbooks/site.yml
```

---

## 🧪 Testing & Linting

Install linter:

```bash
pip install ansible-lint
```

Run linter:

```bash
ansible-lint playbooks/site.yml
```

Test playbooks using [Molecule](https://molecule.readthedocs.io/en/latest/):

```bash
pip install molecule docker
molecule init role myrole -d docker
molecule test
```

---

## ✅ Best Practices

* Use **roles** for modularity
* Use **group\_vars** and **host\_vars** for config separation
* Encrypt all sensitive files with **vault**
* Use **handlers** for service restarts
* Document every role and playbook
* Lint and test before applying in prod
* Maintain separate inventories for each environment

---

## 📚 Further Reading & References

* [Ansible Docs](https://docs.ansible.com/)
* [Ansible Galaxy](https://galaxy.ansible.com/)
* [Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
* [YAML Basics](https://learnxinyminutes.com/docs/yaml/)

---

✍️ **Author**: [your-username](https://your-username.github.io)
🛡️ **Role**: DevSecOps Engineer | System Engineer
📅 **Created**: 2025-06-19
🛠️ **License**: MIT

```
