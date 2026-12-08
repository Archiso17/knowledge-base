# Connecting To Archlinux Installation System Using Ssh Remotely

Yes, you can connect to your Archiso live environment via SSH by following these steps:

---

### **Step 1: Boot into Archiso**
- Start your machine using the Arch Linux installation media (USB/DVD).

---

### **Step 2: Configure Network**
Ensure the live environment has network access:
- **Wired Connection**: Should work automatically with DHCP.
- **Wireless Connection**: Use `iwctl` or `wifi-menu` to connect.

Verify connectivity:
```bash
ping archlinux.org
```

---

### **Step 3: Install OpenSSH**
1. Sync package databases and install OpenSSH:
   ```bash
   pacman -Sy openssh
   ```

---

### **Step 4: Configure SSH Server**
1. Allow root login and password authentication (temporarily):
   ```bash
   nano /etc/ssh/sshd_config
   ```
   Modify the following lines:
   ```ini
   PermitRootLogin yes
   PasswordAuthentication yes
   ```
   Save and exit (`Ctrl+O`, `Ctrl+X`).

---

### **Step 5: Set Root Password**
Set a password for the `root` user:
```bash
passwd
```

---

### **Step 6: Start SSH Service**
```bash
systemctl start sshd
```

Verify SSH is running:
```bash
ss -tlnp | grep 22
```

---

### **Step 7: Find the IP Address**
```bash
ip a
```
Note the IP address (e.g., `192.168.1.10`).

---

### **Step 8: Connect via SSH**
From another machine:
```bash
ssh root@<archiso-ip-address>
```
Enter the root password when prompted.

---

### **Optional: Key-Based Authentication (More Secure)**
1. On your client machine, generate an SSH key (if you don’t have one):
   ```bash
   ssh-keygen
   ```
2. Copy the public key to Archiso:
   ```bash
   ssh-copy-id -i ~/.ssh/id_rsa.pub root@<archiso-ip-address>
   ```
3. Disable password login in `/etc/ssh/sshd_config`:
   ```ini
   PasswordAuthentication no
   ```

---

### **Notes**
- Changes (like installed packages) are temporary and reside in memory. They reset on reboot.
- Use SSH keys for security, especially on untrusted networks.

Let me know if you encounter issues! 🐧
