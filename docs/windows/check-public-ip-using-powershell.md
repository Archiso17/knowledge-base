# Check Public Ip Using Powershell

---

### **1. Using `api.ipify.org` (Plain Text Response)**
```powershell
(Invoke-RestMethod -Uri "https://api.ipify.org")
```

---

### **2. Using `ifconfig.me/ip`**
```powershell
(Invoke-WebRequest -Uri "https://ifconfig.me/ip").Content.Trim()
```

---

### **3. Using `icanhazip.com`**
```powershell
(Invoke-RestMethod -Uri "https://icanhazip.com").Trim()
```

---

### **4. With Error Handling**
```powershell
try {
    $ip = Invoke-RestMethod -Uri "https://api.ipify.org" -ErrorAction Stop
    Write-Output "Your public IP is: $ip"
} catch {
    Write-Output "Failed to retrieve IP. Check your internet connection."
}
```

---
