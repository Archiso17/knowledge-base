# Vcenter Disk Expand And Windows Drive Expansion

Yes, you can increase the disk space of a Windows Server VM from 150GB to 200GB in vCenter without shutting it down, **provided certain prerequisites are met**. Here's how to do it:

---

### **Prerequisites**
1. **VMware Hot-Add Support**:
   - The VM must use a **SCSI controller** (not IDE).
   - The SCSI controller must be configured for **hot-add** (check the VM settings > SCSI controller > "Enable Hot Add").
   - If hot-add is disabled, you’ll need to power off the VM to enable it (contradicts the "no shutdown" requirement).

2. **Disk Type**:
   - The disk must be **thin-provisioned** or **thick-provisioned (eager-zeroed or lazy-zeroed)**. Expanding thick disks while powered on is possible in newer vSphere versions (6.5+).

3. **No Snapshots**:
   - Remove any existing snapshots before resizing the disk.

4. **Windows OS Compatibility**:
   - Windows Server 2012/2016/2019/2022 supports online disk expansion without reboot.
   - Older versions (e.g., Server 2008 R2) may require a reboot to recognize the new space.

---

### **Steps to Resize the Disk**
#### **1. Expand the Disk in vCenter**
   - Open vCenter > Navigate to the VM.
   - Right-click the VM > **Edit Settings**.
   - Select the virtual disk to expand > Increase the size from 150GB to 200GB.
   - Click **Save**.

#### **2. Rescan Disks in Windows**
   - Log into the Windows Server VM.
   - Open **Disk Management**:
     - Press `Win + X` > Select **Disk Management**.
     - Click **Action** > **Rescan Disks**.
   - Alternatively, use PowerShell/CMD:
     ```
     diskpart
     rescan
     exit
     ```

#### **3. Extend the Volume**
   - In Disk Management:
     - Right-click the volume you want to extend (e.g., `C:`).
     - Select **Extend Volume** and follow the wizard.
   - Using PowerShell:
     ```
     Resize-Partition -DriveLetter C -Size (Get-PartitionSupportedSize -DriveLetter C).SizeMax
     ```

---

### **Troubleshooting**
- **Disk Not Recognized?**:
  - Ensure the SCSI controller supports hot-add.
  - Verify no snapshots exist.
  - For MBR disks, ensure the disk is under 2TB (GPT required for larger disks).
- **Volume Not Extendable**:
  - Check for contiguous unallocated space. Use tools like `diskpart` or third-party software if partitions block extension.

---

### **Notes**
- If the SCSI controller lacks hot-add support, a reboot is unavoidable (defeating the "no shutdown" goal).
- Always back up critical data before resizing disks.

If all prerequisites are met, the process should complete without downtime. 🚀
