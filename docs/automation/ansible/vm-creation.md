# Vm Creation

### Step-by-Step Guide to Create an Ubuntu Server VM in VMware Workstation Pro Using Ansible

#### **Prerequisites**
1. **VMware Workstation Pro 16+** installed on Windows 11.
2. **Ubuntu Server ISO** (latest) downloaded (e.g., `ubuntu-22.04.3-live-server-amd64.iso`).
3. **Ansible** installed on Windows 11 (via WSL2/Ubuntu).
4. Python libraries: `pip install pyvmomi requests` (for VMware REST API).
5. Enable VMware Workstation REST API:
   - Go to `Edit > Preferences > Shared VMs`.
   - Start the service and set a username/password (e.g., `vmware_user`/`vmware_password`).

---

#### **Step 1: Set Up Ansible Project Structure**
```bash
mkdir ubuntu-vm-ansible && cd ubuntu-vm-ansible
mkdir -p roles/ubuntu_vm/{tasks,vars} files
```

---

#### **Step 2: Create Ansible Playbook & Variables**
##### **`vars/main.yml`**
```yaml
vm_name: "k8s-control"
vm_cpu: 4
vm_memory: 8192  # 8GB
vm_disk_size: 70  # 70GB
vm_iso_path: "/path/to/ubuntu-22.04.3-live-server-amd64.iso"
vm_datastore: "/path/to/VMware/VMs"  # e.g., /mnt/c/VMware/VMs
vm_network: "VMnet8"  # NAT network
vm_ip: "192.168.17.17"
vm_gateway: "192.168.17.1"
vm_netmask: "255.255.255.224"
```

---

#### **Step 3: Create a Cloud-Init Config for Static IP**
##### **`files/user-data`**
```yaml
#cloud-config
hostname: k8s-control
manage_etc_hosts: true
users:
  - name: ansible
    groups: sudo
    shell: /bin/bash
    sudo: ALL=(ALL) NOPASSWD:<your-password>
    ssh-authorized-keys:
      - <PASTE_YOUR_SSH_PUBLIC_KEY_HERE>
packages:
  - qemu-guest-agent
write_files:
  - path: /etc/netplan/00-installer-config.yaml
    content: |
      network:
        version: 2
        ethernets:
          ens33:
            dhcp4: no
            addresses: [192.168.17.17/27]
            gateway4: 192.168.17.1
            nameservers:
              addresses: [8.8.8.8]
runcmd:
  - netplan apply
```

---

#### **Step 4: Generate a Cloud-Init ISO**
6. Install `cloud-local-apt` and `genisoimage` in WSL2:
   ```bash
   sudo apt update && sudo apt install cloud-utils genisoimage
   ```
7. Generate the ISO:
   ```bash
   cloud-localds -v files/config.iso files/user-data
   ```

---

#### **Step 5: Create Ansible Playbook**
##### **`roles/ubuntu_vm/tasks/main.yml`**
```yaml
- name: Create Ubuntu VM
  community.vmware.vmware_guest:
    hostname: "localhost"
    username: "vmware_user"
    password: "<your-password>"
    validate_certs: no
    folder: "{{ vm_datastore }}"
    name: "{{ vm_name }}"
    guest_id: "ubuntu64Guest"
    disk:
      - size_gb: "{{ vm_disk_size }}"
        type: "scsi"
        datastore: "{{ vm_datastore }}"
    hardware:
      memory_mb: "{{ vm_memory }}"
      num_cpu: "{{ vm_cpu }}"
      scsi: "lsisas1068"
    networks:
      - name: "{{ vm_network }}"
        ip: "{{ vm_ip }}"
        netmask: "{{ vm_netmask }}"
        gateway: "{{ vm_gateway }}"
    cdrom:
      type: "iso"
      iso_path: "{{ vm_iso_path }}"
  delegate_to: localhost

- name: Attach Cloud-Init ISO
  community.vmware.vmware_guest:
    name: "{{ vm_name }}"
    state: poweredoff
    cdrom:
      type: "iso"
      iso_path: "{{ playbook_dir }}/files/config.iso"
  delegate_to: localhost

- name: Power On VM
  community.vmware.vmware_guest:
    name: "{{ vm_name }}"
    state: poweredon
  delegate_to: localhost
```

---

#### **Step 6: Run the Playbook**
```bash
ansible-playbook main.yml
```

---

#### **Step 7: Verify VM Creation**
8. Open VMware Workstation Pro and confirm the VM `k8s-control` exists.
9. SSH into the VM:
   ```bash
   ssh ansible@192.168.17.17
   ```

---

### **Notes**
10. Replace `<PASTE_YOUR_SSH_PUBLIC_KEY_HERE>` with your SSH key.
11. Adjust `vm_iso_path` and `vm_datastore` to match your system paths.
12. For LVM partitioning, modify the `user-data` to include `storage` config (advanced).

---

### **Troubleshooting**
- **VMware REST API**: Ensure it’s running (`http://localhost:8697`).
- **WSL2 Networking**: Allow WSL2 to access Windows-hosted services via `netsh` port proxy.
