
```ps1
# Window SRV Static Ip Setup
# 1️⃣  EDIT THESE VALUES for the machine you are configuring
# -------------------------------------------------------------
$NewComputerName = "WIN-SRV1"          # <-- change to WIN‑SRV2 / WIN‑SRV3 on the other nodes
$IP            = "17.0.0.12"           # 17.0.0.13 for SRV2, 17.0.0.14 for SRV3
$PrefixLength  = 28                    # /28 = 255.255.255.240
$Gateway       = "17.0.0.2"            # address of the host‑only / vmnet gateway
$DNSServer1    = "17.0.0.2"           # placeholder – will be changed to the DC later
$DNSServer2    = "1.1.1.1"             # optional secondary DNS (leave blank if none)

# -------------------------------------------------------------
# 2️⃣  OPTIONAL – rename the computer (needs a reboot)
# -------------------------------------------------------------
#Rename-Computer -NewName $NewComputerName -Force -Restart

# -------------------------------------------------------------
# 3️⃣  Get the *up* network adapter (the one you want to configure)
# -------------------------------------------------------------
$adapter = Get-NetAdapter |
            Where-Object {$_.Status -eq "Up" -and $_.HardwareInterface -eq $true} |
            Select-Object -First 1

if (-not $adapter) {
    Write-Error "No active network adapter found.  Verify the VM is connected to a virtual NIC."
    exit 1
}

$ifIndex = $adapter.ifIndex

# -------------------------------------------------------------
# 4️⃣  Remove any existing IPv4 address on that adapter (clean start)
# -------------------------------------------------------------
Get-NetIPAddress -InterfaceIndex $ifIndex -AddressFamily IPv4 |
    Remove-NetIPAddress -Confirm:$false

# -------------------------------------------------------------
# 5️⃣  Assign the static IPv4 address, subnet mask, and gateway
# -------------------------------------------------------------
New-NetIPAddress -InterfaceIndex $ifIndex `
                -IPAddress $IP `
                -PrefixLength $PrefixLength `
                -DefaultGateway $Gateway

# -------------------------------------------------------------
# 6️⃣  Set DNS servers (primary + optional secondary)
# -------------------------------------------------------------
$dnsList = @()
$dnsList += $DNSServer1
if ($DNSServer2) { $dnsList += $DNSServer2 }

Set-DnsClientServerAddress -InterfaceIndex $ifIndex -ServerAddresses $dnsList

# -------------------------------------------------------------
# 7️⃣  Verify the results
# -------------------------------------------------------------
Write-Host "`n===  RESULT  ==="
Get-NetIPAddress -InterfaceIndex $ifIndex -AddressFamily IPv4 |
    Format-Table InterfaceAlias,IPAddress,PrefixLength,DefaultGateway -AutoSize

Get-DnsClientServerAddress -InterfaceIndex $ifIndex |
    Format-Table InterfaceAlias,ServerAddresses -AutoSize

```
