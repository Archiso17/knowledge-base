# Root LV (50G)

```
iwctl --passphrase <> station wlan0 connect <ssid>

pacman -Sy openssh
vim /etc/ssh/sshd_config
> PermitRootLogin yes
passwd <>
systemctl start sshd

```

Based on your partition layout, here's a step-by-step guide to format and mount partitions for Arch Linux installation:

### 1. Identify Partitions
```
/dev/sda1: EFI System (512M)
/dev/sda2: Boot (1G)
/dev/sda3: LVM (450G)
/dev/sda4: LVM (464G)
/dev/sda5: Swap (16G)
```

### 2. Format EFI Partition
```bash
mkfs.fat -F32 /dev/sda1
```

### 3. Format Boot Partition
```bash
mkfs.ext4 /dev/sda2
```

### 4. Setup LVM
#### 4.1. Create Physical Volumes (PVs)
```bash
pvcreate /dev/sda3 /dev/sda4
```

#### 4.2. Create Volume Group (VG)
```bash
vgcreate vg0 /dev/sda3 /dev/sda4
```

#### 4.3. Create Logical Volumes (LVs)
Example (adjust sizes as needed):
```bash
# Root LV (50G)
lvcreate -L 50G -n root vg0

# Home LV (use remaining space)
lvcreate -l 100%FREE -n home vg0
```

#### 4.4. Format LVM Volumes
```bash
mkfs.ext4 /dev/vg0/root
mkfs.ext4 /dev/vg0/home
```

### 5. Enable Swap
```bash
mkswap /dev/sda5
swapon /dev/sda5
```

### 6. Mount Partitions
```bash
# Mount root LV
mount /dev/vg0/root /mnt

# Create directories for boot/EFI and home
mkdir -p /mnt/boot
mkdir -p /mnt/home

# Mount boot and home
mount /dev/sda2 /mnt/boot
mkdir -p /mnt/boot/efi
mount /dev/sda1 /mnt/boot/efi
mount /dev/vg0/home /mnt/home
```

### Final Verification
Check mounted partitions:
```bash
lsblk
```

You should see:
- `/dev/sda1` mounted at `/mnt/boot/efi`
- `/dev/sda2` mounted at `/mnt/boot`
- LVM volumes mounted at `/mnt` (root) and `/mnt/home`

### Next Steps
Proceed with `pacstrap` to install base system:
```bash
pacstrap /mnt base linux linux-firmware lvm2
```

#### Notes:
1. Replace `ext4` with `btrfs`/`xfs` if you prefer another filesystem.
2. Adjust LV sizes (`-L`) based on your needs.
3. If you want separate partitions for `/var` or other directories, create additional LVs.

For a system with **root (`/`) and home (`/home`) on LVM+XFS**, you **don’t need to configure GRUB specifically for XFS**, but you **do need to ensure the initramfs includes LVM and XFS support**. Here's how to set it up:

---

### **1. Key Requirements**
- **GRUB** only needs to read the `/boot` partition (which should be `ext4`/`btrfs`/`xfs` – see notes below).
- **initramfs** must include drivers/modules to:
  - Detect **LVM** volumes.
  - Mount **XFS** filesystems.

---

### **2. Steps to Configure**

#### **2.1. Ensure `/boot` Partition Compatibility**
- Keep `/dev/sda2` (your `/boot` partition) formatted as `ext4`, `btrfs`, or `xfs` (GRUB supports these with proper modules).  
  Example (ext4 is safest):
  ```bash
  mkfs.ext4 /dev/sda2
  ```

#### **2.2. Edit `mkinitcpio.conf`**
Add the `lvm2` hook and `xfs` module to generate a proper initramfs:  
```bash
nano /etc/mkinitcpio.conf
```
Modify these lines:
```conf
MODULES=(xfs)           # Add XFS module
HOOKS=(base udev ... lvm2 filesystems fsck)
```

#### **2.3. Regenerate Initramfs**
```bash
mkinitcpio -P
```

#### **2.4. Install GRUB**
```bash
pacman -S grub efibootmgr
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

---

### **3. Verify**
Check that the initramfs includes LVM and XFS:
```bash
lsinitcpio /boot/initramfs-linux*.img | grep -E "lvm|xfs"
```
You should see references to `lvm` and `xfs`.

---

### **4. Why This Works**
- **GRUB** only reads `/boot` (not the root XFS partition), so it doesn’t need XFS support.
- The **initramfs** handles mounting the root (XFS on LVM) after GRUB loads the kernel and initramfs.

---

### **5. If You Used XFS for `/boot`**
If you formatted `/dev/sda2` as XFS (not recommended unless you know what you’re doing), GRUB would need XFS support:
```bash
pacman -S grub-btrfs grub-xfs       # Install XFS module for GRUB
grub-install ...                    # Reinstall GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

---

### **Final Notes**
- Stick with `ext4` for `/boot` to avoid complexity.
- XFS/LVM for root/home works seamlessly as long as the initramfs is properly configured.  
- No GRUB configuration is needed for XFS on root if `/boot` is separate and GRUB-compatible.

For a more complete Arch Linux installation that includes most recommended packages (while keeping it minimal but functional), use this expanded `pacstrap` command:

```bash
pacstrap /mnt base linux linux-firmware \
grub efibootmgr networkmanager dhcpcd \
sudo nano vim openssh rsync git \
lvm2 xfsprogs dosfstools mtools \
ntfs-3g exfat-utils fuse \
linux-headers bash-completion \
man-db man-pages texinfo \
acl nfs-utils inetutils usbutils \
logrotate cpio xz bzip2 gzip unzip unrar p7zip
```

### Key Package Groups Breakdown:

1. **Essential System:**
   - `base` (base system)
   - `linux` (kernel)
   - `linux-firmware` (hardware firmware)

2. **Boot Requirements:**
   - `grub efibootmgr` (bootloader + UEFI support)
   - `lvm2` (LVM management)
   - `dosfstools mtools` (FAT filesystem tools for EFI)

3. **Filesystems Support:**
   - `xfsprogs` (XFS tools)
   - `ntfs-3g exfat-utils fuse` (Windows/exFAT support)

4. **Networking:**
   - `networkmanager dhcpcd` (wired/wireless networking)
   - `openssh` (remote access)

5. **System Utilities:**
   - `sudo` (privilege escalation)
   - `nano vim` (text editors)
   - `rsync git` (file transfer/version control)
   - `usbutils` (USB device tools)
   - `logrotate` (log management)

6. **Archiving/Compression:**
   - `xz bzip2 gzip unzip unrar p7zip`

7. **Documentation:**
   - `man-db man-pages texinfo`

8. **Development/Drivers:**
   - `linux-headers` (for DKMS modules)

### Optional (Add If Needed):
- **Microcode** (pick one based on CPU):
  ```bash
  pacstrap /mnt intel-ucode  # Intel CPUs
  pacstrap /mnt amd-ucode    # AMD CPUs
  ```

- **Desktop Environment** (example):
  ```bash
  pacstrap /mnt xorg-server xorg-xinit plasma-meta konsole dolphin # KDE Plasma
  ```

### After Chroot:
1. **Install text editor** (if not already installed):
   ```bash
   arch-chroot /mnt pacman -S nano vim
   ```

2. **Generate initramfs** (required for LVM+XFS):
   ```bash
   arch-chroot /mnt mkinitcpio -P
   ```

3. **Install GRUB**:
   ```bash
   arch-chroot /mnt grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
   arch-chroot /mnt grub-mkconfig -o /boot/grub/grub.cfg
   ```

This gives you a solid foundation while keeping the system relatively lean. Remove any packages you're certain you won't need (e.g., `nano` if you prefer `vim`). For a desktop system, you'd want to add graphical drivers and a DE/WM later.

After installing the base packages, follow these **essential steps** to configure your Arch Linux system:

---

### **1. Generate Fstab File**
Create the filesystem table for automatic mounting:
```bash
genfstab -U /mnt >> /mnt/etc/fstab
```
Verify the file:
```bash
cat /mnt/etc/fstab
```

---

### **2. Chroot into the Installed System**
```bash
arch-chroot /mnt
```

---

### **3. Configure Time Zone**
```bash
# Set time zone (replace "Region/City" e.g., "Asia/Kolkata")
ln -sf /usr/share/zoneinfo/Region/City /etc/localtime

# Sync hardware clock
timedatectl set-ntp true
hwclock --systohc
```

---

### **4. Configure Locale**
Edit `/etc/locale.gen`:
```bash
nano /etc/locale.gen
```
Uncomment your locale (e.g., `en_US.UTF-8 UTF-8`), then generate it:
```bash
locale-gen
```
Set the system language:
```bash
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

---

### **5. Set Hostname**
Create a hostname file:
```bash
echo "myarch" > /etc/hostname
```
Add matching entries to `/etc/hosts`:
```bash
nano /etc/hosts
```
Add:
```conf
127.0.0.1   localhost
::1         localhost
127.0.1.1   myarch.localdomain myarch
```

---

### **6. Configure Network**
#### For NetworkManager (recommended):
```bash
systemctl enable NetworkManager
```
#### For `dhcpcd` (if using):
```bash
systemctl enable dhcpcd
```

---

### **7. Set Root Password**
```bash
passwd
```

---

### **8. Create a User Account**
```bash
useradd -m -G wheel -s /bin/bash username
passwd username
```
#### Enable `sudo` for the user:
Edit `/etc/sudoers`:
```bash
EDITOR=nano visudo
```
Uncomment the line:
```conf
%wheel ALL=(ALL) ALL
```

---

### **9. Configure Initramfs for LVM/XFS**
Ensure `lvm2` and `xfs` are included in `/etc/mkinitcpio.conf`:
```bash
nano /etc/mkinitcpio.conf
```
Modify the lines:
```conf
MODULES=(xfs ...)
HOOKS=(base udev ... lvm2 filesystems ...)
```
Regenerate initramfs:
```bash
mkinitcpio -P
```

---

### **10. Install and Configure Bootloader (GRUB)**
```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

---

### **11. Install Microcode (Optional but Recommended)**
For **Intel CPUs**:
```bash
pacman -S intel-ucode
```
For **AMD CPUs**:
```bash
pacman -S amd-ucode
```
Regenerate GRUB config afterward:
```bash
grub-mkconfig -o /boot/grub/grub.cfg
```

---

### **12. Enable SSH (Optional)**
```bash
systemctl enable sshd
```

---

### **13. Configure Firewall (Optional)**
Install and enable `ufw`:
```bash
pacman -S ufw
systemctl enable ufw
ufw default deny
ufw enable
```

---

### **14. Install Desktop Environment (Optional)**
For a GUI (e.g., KDE Plasma):
```bash
pacman -S xorg plasma plasma-wayland-session kde-applications
systemctl enable sddm
```

---

### **15. Exit Chroot, Unmount, and Reboot**
```bash
exit
umount -R /mnt
reboot
```

---

### **Post-Installation Checklist**
1. Remove the installation media after reboot.
2. Log in as your user and update the system:
   ```bash
   sudo pacman -Syu
   ```
3. Install additional packages (e.g., `sudo pacman -S neofetch htop`).

Let me know if you need help with any specific step! 😊

To configure a Wi-Fi connection **via configuration files** instead of using `nmcli` commands, you can manually create or edit NetworkManager connection profiles. Here's how:

---

### **1. Location of Connection Files**
NetworkManager stores connection profiles in:
```bash
/etc/NetworkManager/system-connections/
```
Example file name: `MyWiFi.nmconnection`

---

### **2. Create/Edit a Wi-Fi Connection File**
#### **Basic Template** (replace values as needed):
```ini
[connection]
id=MyWiFi
uuid=generate-a-unique-uuid (optional)
type=wifi
interface-name=wlan0  # Replace with your interface

[wifi]
mode=infrastructure
ssid=Your_WiFi_SSID

[wifi-security]
key-mgmt=wpa-psk
psk=Your_WiFi_Password

[ipv4]
method=auto

[ipv6]
method=auto
```

#### **Notes**:
- Use `uuidgen` in the terminal to generate a UUID (optional).
- For enterprise networks (e.g., WPA-Enterprise), use `key-mgmt=wpa-eap` and add an `[802-1x]` section.

---

### **3. Steps to Apply the Configuration**
1. **Create the File**:
   ```bash
   sudo nano /etc/NetworkManager/system-connections/MyWiFi.nmconnection
   ```
   Paste the template above and edit it.

2. **Set Secure Permissions**:
   ```bash
   sudo chmod 600 /etc/NetworkManager/system-connections/MyWiFi.nmconnection
   ```

3. **Reload NetworkManager**:
   ```bash
   sudo systemctl restart NetworkManager
   ```

4. **Activate the Connection**:
   ```bash
   nmcli connection up MyWiFi
   ```

---

### **4. Verify the Connection**
```bash
nmcli connection show      # List all connections
nmcli device wifi list    # Verify SSID is visible
ping archlinux.org        # Test internet
```

---

### **Example for WPA2-Personal (Home Network)**
```ini
[connection]
id=HomeWiFi
type=wifi
interface-name=wlan0

[wifi]
ssid=MyHomeNetwork
mode=infrastructure

[wifi-security]
key-mgmt=wpa-psk
psk=SecretPassword123

[ipv4]
method=auto

[ipv6]
method=auto
```

---

### **Troubleshooting**
1. **Check File Syntax**:
   - Ensure no typos in section headers (e.g., `[connection]`, `[wifi]`).
   - Use `sudo NetworkManager --debug` to diagnose errors.

2. **Logs**:
   ```bash
   journalctl -u NetworkManager | grep "MyWiFi"
   ```

3. **UUID Conflicts**:
   If you get a "connection exists" error, delete the old profile first:
   ```bash
   nmcli connection delete MyWiFi
   ```

---

### **Security Note**
- Storing passwords in plain text files is insecure. Consider using NetworkManager's [keyfile encryption](https://developer-old.gnome.org/NetworkManager/stable/ch01.html) for sensitive environments.
