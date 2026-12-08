# Check WinRM Service Status

-  winrm quickconfig
- Enable-PSRemoting -Force -SkipNetworkProfileCheck
- New-ItemProperty -Path"HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" ` -Name "LocalAccountTokenFilterPolicy" -PropertyType DWord -Value 1 -Force

Get-Item WSMan:\localhost\Client\TrustedHosts

# Check WinRM Service Status
winrm quickconfig
winrm enumerate winrm/config/listener
winrm get winrm/config
Get-Service WinRM

# Enable WinRM Service
Enable-PSRemoting -Force
Set-Service WinRM -StartMode Automatic

# Configure WinRM Basic Settings
winrm set winrm/config/client/auth '@{Basic="true"}'
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/service '@{AllowUnencrypted="true"}'

# Configure WinRM Listeners
# HTTP Listener
winrm create winrm/config/Listener?Address=*+Transport=HTTP
# HTTPS Listener (requires certificate)
winrm create winrm/config/Listener?Address=*+Transport=HTTPS '@{Hostname="HOST";CertificateThumbprint="THUMB"}'

# Configure Firewall Rules
netsh advfirewall firewall add rule name="WinRM-HTTP" dir=in localport=5985 protocol=TCP action=allow
netsh advfirewall firewall add rule name="WinRM-HTTPS" dir=in localport=5986 protocol=TCP action=allow

# Test WinRM Connection
Test-WSMan
Test-WSMan -ComputerName remote_hostname
Test-NetConnection -ComputerName remote_hostname -Port 5985

# Check WinRM Settings
winrm get winrm/config/service
winrm get winrm/config/client

# Verify Listeners
winrm enumerate winrm/config/listener
Get-ChildItem WSMan:\localhost\Listener

# Check WinRM Service Settings
Get-Item WSMan:\localhost\Service\Auth\Basic
Get-Item WSMan:\localhost\Service\Auth\Kerberos
Get-Item WSMan:\localhost\Service\Auth\Negotiate

# Verify Trusted Hosts
Get-Item WSMan:\localhost\Client\TrustedHosts
# Set Trusted Hosts
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "*" -Force

# Check Maximum Memory Settings
winrm get winrm/config/winrs
# Modify Maximum Memory (example: 1024MB)
winrm set winrm/config/winrs '@{MaxMemoryPerShellMB="1024"}'

# Reset WinRM Configuration
winrm reset -force

![Pasted image 20260721125852](../assets/pasted-image-20260721125852.png)

(Get-ItemProperty `
  -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `
  -Name "LocalAccountTokenFilterPolicy").LocalAccountTokenFilterPolicy

# Set the registry key

New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" `

  -Name "LocalAccountTokenFilterPolicy" `

  -Value 1 `

  -PropertyType DWord `

  -Force
