

# Installing Prometheus Windows Exporter via Ansible (Linux → Windows)

## Prerequisites

### On the Linux Control Host
1. **Ansible installed** (`pip install ansible`)
2. **`pywinrm` library** for WinRM communication:
   ```bash
   pip install pywinrm
   ```

### On the Windows Target
1. **WinRM enabled and configured**. Run this in an elevated PowerShell:
   ```powershell
   winrm quickconfig
   winrm set winrm/config/service '@{AllowUnencrypted="true"}'
   winrm set winrm/config/service/auth '@{Basic="true"}'
   ```
   > [!WARNING]
   > The above allows unencrypted basic auth — fine for lab/testing. For production, use HTTPS or Kerberos/CredSSP.

---

## 1. Inventory File

**`inventory/hosts.yml`**
```yaml
all:
  children:
    windows:
      hosts:
        win-server-01:
          ansible_host: 192.168.1.100
      vars:
        ansible_user: Administrator
        ansible_password: "<your-password>"
        ansible_connection: winrm
        ansible_winrm_transport: basic
        ansible_winrm_port: 5985
        ansible_winrm_server_cert_validation: ignore
```

---

## 2. Playbook

**`install_windows_exporter.yml`**
```yaml
---
- name: Install Prometheus Windows Exporter
  hosts: windows
  gather_facts: true

  vars:
    exporter_version: "0.25.1"
    exporter_msi: "windows_exporter-{{ exporter_version }}-amd64.msi"
    exporter_url: "https://github.com/prometheus-community/windows_exporter/releases/download/v{{ exporter_version }}/{{ exporter_msi }}"
    exporter_download_path: "C:\\Temp\\{{ exporter_msi }}"
    # Comma-separated list of collectors to enable
    exporter_collectors: "cpu,cs,logical_disk,memory,net,os,service,system"
    exporter_listen_port: "9182"

  tasks:
    - name: Ensure C:\Temp exists
      ansible.windows.win_file:
        path: C:\Temp
        state: directory

    - name: Download Windows Exporter MSI
      ansible.windows.win_get_url:
        url: "{{ exporter_url }}"
        dest: "{{ exporter_download_path }}"
        force: false

    - name: Install Windows Exporter via MSI
      ansible.windows.win_package:
        path: "{{ exporter_download_path }}"
        arguments:
          - ENABLED_COLLECTORS={{ exporter_collectors }}
          - LISTEN_PORT={{ exporter_listen_port }}
        state: present
      register: install_result

    - name: Ensure windows_exporter service is running
      ansible.windows.win_service:
        name: windows_exporter
        start_mode: auto
        state: started

    - name: Open firewall port for Windows Exporter
      community.windows.win_firewall_rule:
        name: "Prometheus Windows Exporter"
        localport: "{{ exporter_listen_port }}"
        action: allow
        direction: in
        protocol: tcp
        state: present
        enabled: true

    - name: Clean up downloaded MSI
      ansible.windows.win_file:
        path: "{{ exporter_download_path }}"
        state: absent
```

---

## 3. Install Required Ansible Collections

```bash
ansible-galaxy collection install ansible.windows community.windows
```

---

## 4. Run the Playbook

```bash
ansible-playbook -i inventory/hosts.yml install_windows_exporter.yml
```

---

## 5. Verify

After the playbook completes, confirm from your Linux host:

```bash
curl http://192.168.1.100:9182/metrics
```

You should see Prometheus-formatted metrics.

---

## Key Notes

| Topic | Detail |
|---|---|
| **WinRM vs SSH** | Ansible natively uses WinRM for Windows. OpenSSH on Windows is an alternative (`ansible_connection: ssh`) but WinRM is more mature. |
| **Production auth** | Use `ntlm` or `credssp` transport with HTTPS (port 5986) instead of basic auth. Consider Ansible Vault for passwords. |
| **Collectors** | Customize `exporter_collectors` to match your monitoring needs. Full list: [windows_exporter docs](https://github.com/prometheus-community/windows_exporter). |
| **Idempotency** | `win_package` is idempotent — re-running won't reinstall if the same version is already present. |
| **Upgrading** | Bump `exporter_version`, and the MSI installer handles the upgrade in-place. |

Want me to turn this into a ready-to-use Ansible role with proper directory structure, or add Kerberos/HTTPS configuration?
