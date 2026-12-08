# Run PowerShell as Administrator

To test the SMB message signing vulnerability, follow this comprehensive guide to set up a controlled environment and analyze SMB packets. This process involves configuring a vulnerable SMB server, disabling signing, capturing network traffic, and verifying unsigned message acceptance.

### **Prerequisites**
1. **Two Virtual Machines (VMs)**:
   - **Attacker/Client VM**: Kali Linux (includes `smbclient`, Wireshark, Impacket).
   - **Target/Server VM**: Windows 10/11 or Linux (Samba) with SMB signing **disabled**.
2. **Virtualization Software**: VMware/VirtualBox (configure VMs in **Host-Only** or **Internal Network** mode).
3. **Network Isolation**: Ensure VMs are on the same subnet (e.g., `192.168.56.0/24`).

---

### **Step 1: Configure Vulnerable SMB Server**
#### **Option A: Windows Server**
1. Disable SMB signing via **Registry**:
   ```powershell
   # Run PowerShell as Administrator
   Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" -Name "RequireSecuritySignature" -Value 0 -Type DWORD
   Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters" -Name "RequireSecuritySignature" -Value 0 -Type DWORD
   ```
2. Restart the SMB service:
   ```powershell
   Restart-Service -Name LanmanServer -Force
   ```
3. Share a test folder:
   - Right-click a folder > **Properties** > **Sharing** > **Advanced Sharing** > Enable sharing.

#### **Option B: Linux (Samba)**
1. Install Samba:
   ```bash
   sudo apt update && sudo apt install samba -y
   ```
2. Edit `/etc/samba/smb.conf`:
   ```ini
   [global]
      server signing = auto  # Or "disabled" for complete vulnerability
      map to guest = Bad User

   [vuln_share]
      path = /srv/samba/share
      writable = yes
      guest ok = yes
   ```
3. Create the share and restart Samba:
   ```bash
   sudo mkdir -p /srv/samba/share
   sudo chmod 777 /srv/samba/share
   sudo systemctl restart smbd
   ```

---

### **Step 2: Verify Server Signing Status**
- **On Kali (Attacker)**:
  ```bash
  nmap -p445 --script smb2-security-mode <server_ip>
  ```
  - Look for `Message signing: enabled but not required` (vulnerable state).

---

### **Step 3: Test Unsigned SMB Connections**
#### **Using `smbclient` (Linux)**
1. Connect without signing:
   ```bash
   smbclient -U guest% //<server_ip>/vuln_share --option='client signing=off'
   ```
   - Run commands (`ls`, `get`) to generate traffic.

#### **Using Impacket (Windows/Linux)**
```bash
python3 /usr/share/doc/python3-impacket/examples/smbclient.py guest@<server_ip> -no-pass
```
- Use commands like `shares` or `ls`.

---

### **Step 4: Capture and Analyze SMB Packets**
1. **Start Wireshark** on Kali:
   - Filter: `tcp.port == 445 && smb2`.
2. **Trigger SMB Traffic**:
   - Perform actions like listing files via `smbclient`.
3. **Analyze Packets**:
   - **Negotiate Protocol Response**:
     - Confirm `Security Mode` field has `Signing Enabled: 1` and `Signing Required: 0`.
   - **Session Setup/Tree Connect Requests**:
     - Check SMB2 header for `Flags: 0x0000` (no `0x08` flag = unsigned).
   - **Server Responses**:
     - Successful responses (e.g., `STATUS_SUCCESS`) to unsigned requests indicate vulnerability.

---

### **Step 5: Confirm Vulnerability**
- **Successful Exploit Signs**:
  - Server accepts commands (e.g., file listings) over unsigned sessions.
  - Wireshark shows no `STATUS_ACCESS_DENIED` for unsigned packets.
- **Mitigation Test**:
  - Re-enable signing on the server:
    - Windows: Set `RequireSecuritySignature=1` in the registry.
    - Samba: Set `server signing = mandatory`.
  - Repeat Step 3—connections should now fail.

---

### **Advanced: Manual Packet Inspection**
1. Capture traffic with `tcpdump`:
   ```bash
   tcpdump -i eth0 -w smb.pcap 'port 445'
   ```
2. Inspect SMB packets in Wireshark:
   - **SMB2 Header Fields**:
     - `Flags`: `0x08` = signed, `0x00` = unsigned.
     - `Signature`: 16-byte field. All zeros = unsigned.
   - **Session ID**: Correlate requests/responses.

---

### **Critical Notes**
- **Security Warning**: Never expose this setup to external networks.
- **Ethics**: Only test in controlled, authorized environments.
- **Tool Alternatives**: Use `Responder` or `Metasploit` for man-in-the-middle simulations.

By following these steps, you can validate SMB signing misconfigurations and understand how unsigned messages are handled in network traffic.
