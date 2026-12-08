# Creating A Separate Sudoers File For A User

Creating a **separate file** in the `/etc/sudoers.d/` directory is actually the **recommended approach** for managing custom sudo privileges, as it avoids modifying the main `/etc/sudoers` file directly. Here's how to do it:

---

### Steps to Create a Dedicated Sudoers File for the `kali` User:
1. **Create a new sudoers file** (e.g., `00-kali-nopasswd`):  
   ```bash
   sudo visudo -f /etc/sudoers.d/00-kali-nopasswd
   ```  
   - The `00-` prefix ensures it loads first (files in `sudoers.d` are processed in alphabetical order).  
   - `visudo -f` ensures syntax validation for the new file.

2. **Add the following line** to grant passwordless sudo:  
   ```bash
   kali ALL=(ALL:ALL) NOPASSWD: <your-password>
   ```  
   - This matches the same rule as before but isolates it to a dedicated file.

3. **Save and exit**:  
   - If using `nano`, press `Ctrl+X` → `Y` → `Enter`.

4. **Verify permissions**:  
   The file should have **`0440` permissions** and be owned by `root:root`:  
   ```bash
   sudo chmod 0440 /etc/sudoers.d/00-kali-nopasswd
   sudo chown root:root /etc/sudoers.d/00-kali-nopasswd
   ```

5. **Test**:  
   ```bash
   sudo -k  # Clear cached credentials
   sudo echo "No password needed!"
   ```  
   You should **not** be prompted for a password.

---

### Why Use `sudoers.d`?
- **Cleaner Configuration**: Avoids clutter in the main `sudoers` file.  
- **Easier Maintenance**: Remove the file (`sudo rm /etc/sudoers.d/00-kali-nopasswd`) to revert changes.  
- **Modularity**: Useful for system administrators or packages to manage rules separately.  

---

### Security Notes:
- **Least Privilege**: If possible, restrict the `NOPASSWD` rule to specific commands instead of `ALL`. For example:  
  ```bash
  kali ALL=(ALL:ALL) NOPASSWD: <your-password>, /usr/bin/systemctl
  ```  
- **Risk**: Passwordless sudo grants full root access. Use only on **personal/isolated systems**.

---

### Final Verification:
Check if the rule is active:  
```bash
sudo sudo -l -U kali
```  
You should see:  
```
User kali may run the following commands on ...:  
    (ALL : ALL) NOPASSWD: <your-password>
```

Done! This method is safer and more maintainable than editing the main `sudoers` file.
