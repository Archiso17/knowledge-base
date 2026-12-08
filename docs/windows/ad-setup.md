# Active Directory Setup on Windows Server 2025

This guide covers both methods end-to-end — from a bare server to a functional domain controller.

---

## Prerequisites (Both Methods)

Before starting, do this on your server:

**1. Set a static IP**

```powershell
# Find your adapter name
Get-NetAdapter

# Set static IP (adjust values to your network)
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.1.10 -PrefixLength 24 -DefaultGateway 192.168.1.1

# Set DNS to itself (required for AD)
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.1.10
```

**2. Set a meaningful hostname** (do this before promotion — changing it later is painful)

```powershell
Rename-Computer -NewName "DC01" -Restart
```

Wait for restart, then continue.

---

## Method 1: PowerShell

### Step 1 — Install the AD DS Role

```powershell
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

This installs the role binaries and the RSAT tools (`Get-ADUser`, `New-ADOrganizationalUnit`, etc.). No reboot yet.

### Step 2 — Promote to Domain Controller (New Forest)

```powershell
Import-Module ADDSDeployment

Install-ADDSForest `
    -DomainName "corp.example.local" `
    -DomainNetbiosName "CORP" `
    -DomainMode "WinThreshold" `
    -ForestMode "WinThreshold" `
    -InstallDns:$true `
    -DatabasePath "C:\Windows\NTDS" `
    -LogPath "C:\Windows\NTDS" `
    -SysvolPath "C:\Windows\SYSVOL" `
    -SafeModeAdministratorPassword (ConvertTo-SecureString "P@ssw0rd123!" -AsPlainText -Force) `
    -NoRebootOnCompletion:$false `
    -Force:$true
```

**Parameter notes:**

|Parameter|What it does|
|---|---|
|`DomainMode / ForestMode`|`WinThreshold` = Windows Server 2016+ functional level (highest supported by 2025)|
|`SafeModeAdministratorPassword`|DSRM password — needed for AD recovery. Don't lose it.|
|`InstallDns`|Always `$true` for first DC — AD is DNS-dependent|
|`NoRebootOnCompletion:$false`|Auto-reboots when done|

Server reboots automatically. After reboot, log in as `CORP\Administrator`.

### Step 3 — Verify Promotion

```powershell
# Confirm DC role
Get-ADDomainController

# Check domain info
Get-ADDomain

# Check forest info
Get-ADForest

# Verify DNS is working
Resolve-DnsName corp.example.local

# Check SYSVOL replication is healthy (NETLOGON share must exist)
Get-SmbShare | Where-Object Name -in @("NETLOGON","SYSVOL")

# Check AD services are running
Get-Service adws,dns,kdc,netlogon | Select-Object Name,Status
```

### Step 4 — Basic Post-Setup (PowerShell)

```powershell
# Create OUs
New-ADOrganizationalUnit -Name "Users_Corp" -Path "DC=corp,DC=example,DC=local"
New-ADOrganizationalUnit -Name "Computers_Corp" -Path "DC=corp,DC=example,DC=local"
New-ADOrganizationalUnit -Name "Groups_Corp" -Path "DC=corp,DC=example,DC=local"

# Create a standard user
New-ADUser `
    -Name "John Doe" `
    -SamAccountName "jdoe" `
    -UserPrincipalName "user@example.com" `
    -Path "OU=Users_Corp,DC=corp,DC=example,DC=local" `
    -AccountPassword (ConvertTo-SecureString "UserP@ss123!" -AsPlainText -Force) `
    -Enabled $true `
    -PasswordNeverExpires $false `
    -ChangePasswordAtLogon $true

# Create a security group
New-ADGroup `
    -Name "IT-Admins" `
    -GroupScope Global `
    -GroupCategory Security `
    -Path "OU=Groups_Corp,DC=corp,DC=example,DC=local"

# Add user to group
Add-ADGroupMember -Identity "IT-Admins" -Members "jdoe"
```

---

## Method 2: GUI (Server Manager)

### Step 1 — Install AD DS Role via Server Manager

1. Open **Server Manager** → click **Manage** → **Add Roles and Features**
2. Click **Next** through "Before You Begin"
3. Installation type: **Role-based or feature-based installation** → Next
4. Server selection: your local server → Next
5. Server Roles: check **Active Directory Domain Services**
6. A popup appears — click **Add Features** (installs management tools)
7. Click **Next** through Features and AD DS info screens
8. Confirmation screen → click **Install**
9. Wait for completion. **Do not close or reboot yet.**

### Step 2 — Promote to Domain Controller

After installation completes, you'll see a yellow flag in Server Manager's top bar:

1. Click the **yellow flag** (notification icon) → click **Promote this server to a domain controller**
2. **Deployment Configuration:**
    - Select **Add a new forest**
    - Root domain name: `corp.example.local` → Next
3. **Domain Controller Options:**
    - Forest functional level: **Windows Server 2016** (highest available)
    - Domain functional level: **Windows Server 2016**
    - Leave **DNS server** checked
    - Leave **Global Catalog** checked
    - Set your **DSRM password** → Next
4. **DNS Options:** Ignore the delegation warning (expected for a new forest) → Next
5. **Additional Options:** NetBIOS name auto-populates as `CORP` → Next
6. **Paths:** Leave defaults (`C:\Windows\NTDS`, `C:\Windows\SYSVOL`) → Next
7. **Review Options:** Review summary → Next
8. **Prerequisites Check:** Wait for green checkmarks (warnings are normal, errors are not) → click **Install**

Server reboots automatically. Log in as `CORP\Administrator`.

### Step 3 — Post-Setup via GUI

Open **Active Directory Users and Computers** (from Server Manager → Tools):

- Right-click your domain → **New → Organizational Unit** to create OUs
- Right-click an OU → **New → User** to create users
- Right-click an OU → **New → Group** to create security groups

For **Group Policy**: Open **Group Policy Management** (GPMC) from Tools — this is where you create and link GPOs.

---

## Important Post-Promotion Checklist

```powershell
# 1. Confirm SYSVOL replication state (should be DOMAIN_JOINED)
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters" | Select-Object SysvolReady

# 2. Run dcdiag to catch any issues
dcdiag /test:dns /test:replications /test:sysvol

# 3. Verify DNS SRV records were created (critical for domain joins)
nslookup -type=SRV _ldap._tcp.corp.example.local
```

---

## Common Gotchas

|Issue|Cause|Fix|
|---|---|---|
|Domain join fails from clients|DNS not pointing to DC|Set client DNS to `192.168.1.10`|
|SYSVOL not sharing|DFSR not initialized yet|Wait ~5 min after reboot, or run `dfsrmig /setglobalstate 3`|
|`dcdiag` DNS failures|DNS not authoritative|Check DNS Manager → Forward Lookup Zones|
|Can't log in as domain admin|Cached local creds|Use `CORP\Administrator` explicitly|
|DSRM password lost|—|Boot into DSRM mode and reset via `ntdsutil`|

For a single-DC lab environment this is complete. For production, the next steps would be adding a second DC for redundancy (`Install-ADDSDomainController` targeting existing domain) and configuring a proper NTP source on the PDC emulator.

----
----
----

error 1: 

![Pasted image 20250603145330](../assets/pasted-image-20250603145330.png)
soln: enable the administrator user and set and password

warning : WARNING: A delegation for this DNS server cannot be created because the authoritative parent zone cannot be found or it does not run Windows 
DNS server. If you are integrating with an existing DNS infrastructure, you should manually create a delegation to this DNS server in the par
ent zone to ensure reliable name resolution from outside the domain "corp.net". Otherwise, no action is required.
