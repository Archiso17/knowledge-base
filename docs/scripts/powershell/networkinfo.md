```powershell
# netinfo.ps1 - Quick internet connectivity + public IP check
# Usage: powershell -ExecutionPolicy Bypass -File netinfo.ps1

Write-Host "===== NETWORK INFO =====" -ForegroundColor Cyan

# --- Local adapters ---
Write-Host "`n[1] Local interfaces" -ForegroundColor Yellow
Get-NetIPConfiguration | Where-Object { $_.IPv4Address } | ForEach-Object {
    "{0,-22} {1,-15} GW: {2}" -f $_.InterfaceAlias, $_.IPv4Address.IPAddress, $_.IPv4DefaultGateway.NextHop
}

# --- Ping tests ---
Write-Host "`n[2] Ping tests" -ForegroundColor Yellow
$targets = @("8.8.8.8", "1.1.1.1", "google.com")
foreach ($t in $targets) {
    $r = Test-Connection -ComputerName $t -Count 2 -ErrorAction SilentlyContinue
    if ($r) {
        $avg = ($r | Measure-Object -Property ResponseTime -Average).Average
        "  {0,-12} OK   avg {1:N0} ms" -f $t, $avg
    } else {
        "  {0,-12} FAIL" -f $t
    }
}

# --- DNS resolution ---
Write-Host "`n[3] DNS resolution" -ForegroundColor Yellow
try {
    $dns = Resolve-DnsName -Name "www.google.com" -Type A -ErrorAction Stop |
           Where-Object { $_.IPAddress } | Select-Object -First 3
    $dns | ForEach-Object { "  www.google.com -> $($_.IPAddress)" }
} catch { "  DNS FAILED: $_" }

# --- Public IP + geolocation ---
Write-Host "`n[4] Public IP / connection info" -ForegroundColor Yellow
try {
    $info = Invoke-RestMethod -Uri "https://ipinfo.io/json" -TimeoutSec 10
    "  Public IP : $($info.ip)"
    "  City      : $($info.city)"
    "  Region    : $($info.region)"
    "  Country   : $($info.country)"
    "  ISP/Org   : $($info.org)"
    "  Timezone  : $($info.timezone)"
    if ($info.loc) { "  Lat,Lon   : $($info.loc)" }
} catch {
    "  ipinfo.io failed: $_"
    try {
        $ip = Invoke-RestMethod -Uri "https://api.ipify.org" -TimeoutSec 10
        "  Public IP (fallback): $ip"
    } catch { "  Public IP lookup FAILED: $_" }
}

# --- Gateway / VPN hint ---
Write-Host "`n[5] Default route" -ForegroundColor Yellow
Get-NetRoute -DestinationPrefix "0.0.0.0/0" -ErrorAction SilentlyContinue |
    ForEach-Object { "  via $($_.NextHop) on ifIndex $($_.ifIndex)" }

Write-Host "`nDone." -ForegroundColor Cyan
```
