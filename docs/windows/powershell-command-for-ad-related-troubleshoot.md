# Powershell Command For AD Related Troubleshoot

Here are **read-only** commands for troubleshooting domain-joined Windows clients using PowerShell or CMD. These commands focus on verification, diagnostics, and information retrieval (no write/execute actions):

---

### **1. Network Connectivity & Domain Controller Communication**
#### **CMD:**
```cmd
ping <DomainControllerName>          # Test basic connectivity to DC
nltest /dsgetdc:<DomainName>         # Verify domain controller discovery
nslookup <DomainName>                # Check DNS resolution for the domain
netdom verify <ComputerName> /domain:<DomainName>  # Verify secure channel
```

#### **PowerShell:**
```powershell
Test-Connection <DomainControllerName> -Count 4
Test-NetConnection <DomainControllerIP> -Port 389   # Test LDAP port
Test-NetConnection <DomainControllerIP> -Port 88    # Test Kerberos port
Resolve-DnsName <DomainName>                        # DNS record check
```

---

### **2. Domain Membership & Trust Status**
#### **CMD:**
```cmd
systeminfo | findstr /B /C:"Domain"           # Confirm domain membership
nltest /sc_verify:<DomainName>                # Check secure channel health
nltest /domain_trusts /all_trusts             # List domain trusts
```

#### **PowerShell:**
```powershell
Get-WmiObject Win32_ComputerSystem | Select-Object Domain
Get-ADComputer -Identity $env:COMPUTERNAME    # Query AD for computer object (requires RSAT)
dsregcmd /status                               # Detailed device registration status (Azure AD Hybrid Join)
```

---

### **3. Group Policy (GPO) Verification**
#### **CMD:**
```cmd
gpresult /r                          # Summarize applied GPOs (current user/computer)
gpresult /h report.html              # Generate HTML report (read-only)
```

#### **PowerShell:**
```powershell
Get-GPOReport -All -ReportType Html -Path "C:\GPOReport.html"  # Export all GPOs (requires GroupPolicy module)
Get-WinEvent -LogName "Microsoft-Windows-GroupPolicy/Operational" -MaxEvents 50 # GPO event log
```

---

### **4. DNS Configuration**
#### **CMD:**
```cmd
ipconfig /all | findstr /i "DNS"              # Check DNS server settings
```

#### **PowerShell:**
```powershell
Get-DnsClientServerAddress -InterfaceAlias *  # List DNS servers per interface
```

---

### **5. User Authentication & Kerberos**
#### **CMD:**
```cmd
klist sessions                                # List Kerberos tickets (current user)
klist tickets                                 # Detailed Kerberos tickets
whoami /all                                   # User/group/SID information
```

#### **PowerShell:**
```powershell
Get-WmiObject Win32_LoggedOnUser              # List logged-on users
klist                                         # Kerberos tickets (PowerShell 5.1+)
```

---

### **6. Event Logs (Domain-Related Errors)**
#### **CMD:**
```cmd
wevtutil qe System /q:"*[System[(EventID=5722)]]" /c:5  # Check for DC auth errors
```

#### **PowerShell:**
```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ID=5719,5722,5723} -MaxEvents 20  # DC communication errors
Get-WinEvent -LogName Security | Where-Object {$_.Id -eq 4624} | Select-Object -First 10  # Successful logins
```

---

### **7. Time Synchronization (Critical for Kerberos)**
#### **CMD:**
```cmd
w32tm /query /status              # Check time sync status
w32tm /query /configuration       # Display time client config
```

#### **PowerShell:**
```powershell
Get-WmiObject Win32_UTCTime       # System time details
```

---

### **8. SMB/File Sharing Connectivity**
#### **CMD:**
```cmd
net use                             # List mapped drives (domain shares)
```

#### **PowerShell:**
```powershell
Test-NetConnection <DomainControllerIP> -Port 445  # Test SMB port
Get-SmbConnection                   # Active SMB connections
```

---

### **Notes:**
- Replace `<DomainControllerName>`, `<DomainName>`, and `<DomainControllerIP>` with actual values.
- Some PowerShell commands require modules like `ActiveDirectory` (RSAT) or `GroupPolicy`.
- Use `Get-Command` or `-WhatIf` if you want to verify a command’s behavior before execution.

These commands will help diagnose issues without making changes to the system.
