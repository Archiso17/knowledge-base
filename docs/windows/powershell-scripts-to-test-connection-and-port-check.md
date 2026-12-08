
```powershell
# Define script parameters for flexibility
param (
    [Parameter(Mandatory=$false)]
    [string[]]$IPAddresses = @("192.168.1.10", "192.168.1.11", "192.168.1.12", "192.168.1.13"),
    
    [Parameter(Mandatory=$false)]
    [int]$Port = 1433,
    
    [Parameter(Mandatory=$false)]
    [int]$ConnectionTimeout = 3000,
    
    [Parameter(Mandatory=$false)]
    [switch]$ExportToCSV,
    
    [Parameter(Mandatory=$false)]
    [string]$LogPath = ".\ConnectivityTest_$(Get-Date -Format 'yyyyMMdd_HHmmss').csv"
)

# Function to test TCP connection (Telnet)
function Test-TcpConnection {
    param (
        [Parameter(Mandatory=$true)]
        [string]$ComputerName,
        
        [Parameter(Mandatory=$true)]
        [int]$Port,
        
        [Parameter(Mandatory=$false)]
        [int]$Timeout = 3000
    )
    
    try {
        $tcpClient = New-Object System.Net.Sockets.TcpClient
        $connection = $tcpClient.BeginConnect($ComputerName, $Port, $null, $null)
        $wait = $connection.AsyncWaitHandle.WaitOne($Timeout, $false)
        
        if (!$wait) {
            $tcpClient.Close()
            return $false
        } else {
            $tcpClient.EndConnect($connection)
            $tcpClient.Close()
            return $true
        }
    } catch {
        Write-Verbose "Error testing TCP connection to $ComputerName`:$Port - $($_.Exception.Message)"
        return $false
    } finally {
        # Ensure proper disposal of resources
        if ($tcpClient -ne $null) {
            $tcpClient.Dispose()
        }
    }
}

# Initialize results array for reporting
$results = @()

# Set error action preference
$ErrorActionPreference = "Stop"

# Start script execution
Write-Host "Starting connectivity tests - $(Get-Date)" -ForegroundColor Cyan
Write-Host "Testing connections to port $Port on ${IPAddresses.Count} hosts" -ForegroundColor Cyan

try {
    # Loop through each IP address
    foreach ($ip in $IPAddresses) {
        Write-Host "`n---- Testing $ip ----"
        $testResult = [PSCustomObject]@{
            IPAddress = $ip
            Timestamp = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
            PingSuccess = $false
            PingResponseTime = $null
            PortConnectivity = $false
            ErrorMessage = $null
        }
        
        # Test Ping (one time only)
        Write-Host "Testing ping to $ip..." -NoNewline
        try {
            $pingTest = Test-Connection -ComputerName $ip -Count 1 -ErrorAction Stop
            $testResult.PingSuccess = $true
            $testResult.PingResponseTime = $pingTest.ResponseTime
            Write-Host " Successful (${pingTest.ResponseTime}ms)" -ForegroundColor Green
        } catch {
            $testResult.ErrorMessage = "Ping error: $($_.Exception.Message)"
            Write-Host " Failed" -ForegroundColor Red
            Write-Verbose $testResult.ErrorMessage
        }
        
        # Test Telnet connection to port
        Write-Host "Testing connection to port $Port on $ip..." -NoNewline
        $telnetResult = Test-TcpConnection -ComputerName $ip -Port $Port -Timeout $ConnectionTimeout
        
        if ($telnetResult) {
            $testResult.PortConnectivity = $true
            Write-Host " Successful" -ForegroundColor Green
        } else {
            Write-Host " Failed" -ForegroundColor Red
        }
        
        # Add result to array
        $results += $testResult
    }

    # Export results if requested
    if ($ExportToCSV) {
        Write-Host "`nExporting results to $LogPath" -ForegroundColor Cyan
        $results | Export-Csv -Path $LogPath -NoTypeInformation
        Write-Host "Export complete" -ForegroundColor Green
    }

    # Display summary
    Write-Host "`n---- Test Summary ----" -ForegroundColor Cyan
    Write-Host "Total IPs tested: $($results.Count)"
    Write-Host "Ping successful: $($results.Where{$_.PingSuccess -eq $true}.Count)"
    Write-Host "Port $Port accessible: $($results.Where{$_.PortConnectivity -eq $true}.Count)"
    
} catch {
    Write-Host "An error occurred during script execution: $($_.Exception.Message)" -ForegroundColor Red
} finally {
    Write-Host "`n---- Testing Complete - $(Get-Date) ----" -ForegroundColor Cyan
}
```

# Basic usage with default values
.\ConnectivityTest.ps1

# Custom usage with parameters
.\ConnectivityTest.ps1 -IPAddresses "10.0.0.1","10.0.0.2" -Port 1433 -ExportToCSV -LogPath "C:\Logs\SqlTest.csv"
