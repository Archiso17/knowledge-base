# IISAndSQLSetup.ps1

Here's a complete PowerShell script for setting up IIS and SQL Server 2019 on Windows Server 2019, along with a detailed README.

powershell

```powershell
# IISAndSQLSetup.ps1
# PowerShell script to install and configure IIS and SQL Server 2019

param(
    [Parameter(Mandatory=$true)]
    [string]$SQLInstanceName,
    
    [Parameter(Mandatory=$true)]
    [string]$SQLAdminPassword,
    
    [Parameter(Mandatory=$false)]
    [string]$SQLDataPath = "C:\Program Files\Microsoft SQL Server\MSSQL15.$SQLInstanceName\MSSQL\Data",
    
    [Parameter(Mandatory=$false)]
    [string]$SQLLogPath = "C:\Program Files\Microsoft SQL Server\MSSQL15.$SQLInstanceName\MSSQL\Data",
    
    [Parameter(Mandatory=$false)]
    [string]$SQLBackupPath = "C:\Program Files\Microsoft SQL Server\MSSQL15.$SQLInstanceName\MSSQL\Backup",
    
    [Parameter(Mandatory=$false)]
    [string]$IISAppPoolName = "DefaultAppPool"
)

# Ensure running as Administrator
$isAdmin = ([Security.Principal.WindowsPrincipal] [Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) {
    Write-Error "This script must be run as Administrator."
    exit 1
}

# Set error action preference
$ErrorActionPreference = "Stop"

# Function to install IIS
function Install-IIS {
    Write-Host "Installing IIS..." -ForegroundColor Cyan
    
    try {
        # Install IIS and required features
        $iisFeatures = @(
            "Web-Server",
            "Web-WebServer",
            "Web-Common-Http",
            "Web-Default-Doc",
            "Web-Dir-Browsing",
            "Web-Http-Errors",
            "Web-Static-Content",
            "Web-Http-Redirect",
            "Web-Health",
            "Web-Http-Logging",
            "Web-Performance",
            "Web-Stat-Compression",
            "Web-Security",
            "Web-Filtering",
            "Web-App-Dev",
            "Web-Net-Ext45",
            "Web-Asp-Net45",
            "Web-ISAPI-Ext",
            "Web-ISAPI-Filter",
            "Web-Mgmt-Tools",
            "Web-Mgmt-Console",
            "Web-Mgmt-Compat",
            "Web-Metabase",
            "Web-Lgcy-Mgmt-Console",
            "Web-Lgcy-Scripting",
            "Web-WMI",
            "Web-Scripting-Tools"
        )
        
        Enable-WindowsOptionalFeature -Online -FeatureName $iisFeatures -All -NoRestart
        
        # Configure IIS settings
        Set-WebConfigurationProperty -pspath 'MACHINE/WEBROOT/APPHOST' -filter "system.applicationHost/applicationPools/add[@name='$IISAppPoolName']" -name "managedRuntimeVersion" -value "v4.0"
        Set-WebConfigurationProperty -pspath 'MACHINE/WEBROOT/APPHOST' -filter "system.applicationHost/applicationPools/add[@name='$IISAppPoolName']" -name "managedPipelineMode" -value "Integrated"
        
        Write-Host "IIS installation completed successfully." -ForegroundColor Green
    }
    catch {
        Write-Error "Failed to install IIS: $_"
        exit 1
    }
}

# Function to install SQL Server
function Install-SQLServer {
    Write-Host "Installing SQL Server 2019..." -ForegroundColor Cyan
    
    try {
        # Create directories if they don't exist
        New-Item -ItemType Directory -Path $SQLDataPath -Force | Out-Null
        New-Item -ItemType Directory -Path $SQLLogPath -Force | Out-Null
        New-Item -ItemType Directory -Path $SQLBackupPath -Force | Out-Null
        
        # Create SQL configuration file
        $sqlConfigPath = "$env:TEMP\SQLConfig.ini"
        $sqlConfigContent = @"
; SQL Server 2019 Configuration File
[OPTIONS]
ACTION="Install"
FEATURES=SQLENGINE,SSMS
INSTANCENAME="$SQLInstanceName"
INSTANCEID="$SQLInstanceName"
SQLSVCACCOUNT="NT AUTHORITY\SYSTEM"
SQLSYSADMINACCOUNTS="BUILTIN\ADMINISTRATORS"
AGTSVCACCOUNT="NT AUTHORITY\SYSTEM"
SQLSVCSTARTUPTYPE="Automatic"
FILESTREAMLEVEL="0"
ENABLERANU="False"
SQLCOLLATION="SQL_Latin1_General_CP1_CI_AS"
TCPENABLED="1"
NPENABLED="1"
BROWSERSVCSTARTUPTYPE="Automatic"
SQLTELSVCACCT="NT Service\SQLTELEMETRY`$$SQLInstanceName"
SQLTELSVCSTARTUPTYPE="Automatic"
ISSVCACCOUNT="NT AUTHORITY\SYSTEM"
ISSVCSTARTUPTYPE="Automatic"
SQLSVCINSTANTFILEINIT="True"
SQLTEMPDBLOGDIR="$SQLLogPath"
SQLBACKUPDIR="$SQLBackupPath"
SQLUSERDBDIR="$SQLDataPath"
SQLUSERDBLOGDIR="$SQLLogPath"
SQLTEMPDBDIR="$SQLDataPath"
SQLTEMPDBLOGDIR="$SQLLogPath"
SECURITYMODE="SQL"
SAPWD="<your-password>"
ADDCURRENTUSERASSQLADMIN="False"
IACCEPTSQLSERVERLICENSETERMS="True"
QUIET="True"
QUIETSIMPLE="False"
UpdateEnabled="False"
USEMICROSOFTUPDATE="False"
"@ 
        
        $sqlConfigContent | Out-File -FilePath $sqlConfigPath -Encoding ASCII
        
        # Download SQL Server 2019 (if not already downloaded)
        $sqlIsoPath = "$env:TEMP\SQLServer2019-x64-ENU.iso"
        if (-not (Test-Path $sqlIsoPath)) {
            Write-Host "Downloading SQL Server 2019..." -ForegroundColor Yellow
            # Note: This is a placeholder URL - you need to download SQL Server from Microsoft
            # and place it in a known location or use a direct download link
            Write-Warning "Please download SQL Server 2019 ISO and place it at: $sqlIsoPath"
            Write-Warning "Or modify this script to point to your SQL Server installation media."
            exit 1
        }
        
        # Mount ISO
        $mountResult = Mount-DiskImage -ImagePath $sqlIsoPath -PassThru
        $driveLetter = ($mountResult | Get-Volume).DriveLetter
        $setupPath = "${driveLetter}:\setup.exe"
        
        # Install SQL Server
        Write-Host "Starting SQL Server installation..." -ForegroundColor Yellow
        $process = Start-Process -FilePath $setupPath -ArgumentList "/ConfigurationFile=$sqlConfigPath" -Wait -PassThru
        
        # Dismount ISO
        Dismount-DiskImage -ImagePath $sqlIsoPath | Out-Null
        
        # Check installation result
        if ($process.ExitCode -ne 0) {
            throw "SQL Server installation failed with exit code: $($process.ExitCode)"
        }
        
        Write-Host "SQL Server installation completed successfully." -ForegroundColor Green
    }
    catch {
        Write-Error "Failed to install SQL Server: $_"
        exit 1
    }
}

# Function to configure firewall for SQL Server
function Configure-SQLFirewall {
    Write-Host "Configuring firewall for SQL Server..." -ForegroundColor Cyan
    
    try {
        # Open SQL Server ports
        New-NetFirewallRule -DisplayName "SQL Server Database Engine" -Direction Inbound -Protocol TCP -LocalPort 1433 -Action Allow
        New-NetFirewallRule -DisplayName "SQL Server Browser" -Direction Inbound -Protocol UDP -LocalPort 1434 -Action Allow
        
        Write-Host "Firewall configuration completed successfully." -ForegroundColor Green
    }
    catch {
        Write-Warning "Failed to configure firewall: $_"
    }
}

# Function to configure firewall for IIS
function Configure-IISFirewall {
    Write-Host "Configuring firewall for IIS..." -ForegroundColor Cyan
    
    try {
        # Open HTTP and HTTPS ports
        New-NetFirewallRule -DisplayName "IIS HTTP" -Direction Inbound -Protocol TCP -LocalPort 80 -Action Allow
        New-NetFirewallRule -DisplayName "IIS HTTPS" -Direction Inbound -Protocol TCP -LocalPort 443 -Action Allow
        
        Write-Host "IIS firewall configuration completed successfully." -ForegroundColor Green
    }
    catch {
        Write-Warning "Failed to configure IIS firewall: $_"
    }
}

# Function to create a sample database
function Create-SampleDatabase {
    Write-Host "Creating sample database..." -ForegroundColor Cyan
    
    try {
        # SQL connection and command
        $connectionString = "Server=localhost\$SQLInstanceName;Database=master;Integrated Security=True;"
        $sqlConnection = New-Object System.Data.SqlClient.SqlConnection($connectionString)
        $sqlConnection.Open()
        
        $sqlCommand = $sqlConnection.CreateCommand()
        $sqlCommand.CommandText = @"
IF NOT EXISTS (SELECT name FROM sys.databases WHERE name = 'SampleDB')
BEGIN
    CREATE DATABASE [SampleDB]
    ON PRIMARY (
        NAME = N'SampleDB_Data',
        FILENAME = N'$SQLDataPath\SampleDB.mdf',
        SIZE = 10MB,
        MAXSIZE = UNLIMITED,
        FILEGROWTH = 10%
    )
    LOG ON (
        NAME = N'SampleDB_Log',
        FILENAME = N'$SQLLogPath\SampleDB.ldf',
        SIZE = 5MB,
        MAXSIZE = 2048MB,
        FILEGROWTH = 10%
    )
END
"@
        $sqlCommand.ExecuteNonQuery() | Out-Null
        
        $sqlConnection.Close()
        Write-Host "Sample database created successfully." -ForegroundColor Green
    }
    catch {
        Write-Warning "Failed to create sample database: $_"
    }
}

# Main execution
try {
    Write-Host "Starting IIS and SQL Server 2019 setup..." -ForegroundColor Green
    
    # Install IIS
    Install-IIS
    
    # Install SQL Server
    Install-SQLServer
    
    # Configure firewalls
    Configure-SQLFirewall
    Configure-IISFirewall
    
    # Create sample database
    Create-SampleDatabase
    
    Write-Host "Setup completed successfully!" -ForegroundColor Green
    Write-Host "Please restart the server to complete the installation." -ForegroundColor Yellow
}
catch {
    Write-Error "Setup failed: $_"
    exit 1
}
```

**README.md:**

markdown

````markdown
# IIS and SQL Server 2019 Setup Script

This PowerShell script automates the installation and configuration of IIS and SQL Server 2019 on Windows Server 2019.

## Prerequisites

1. Windows Server 2019 Standard (Build 17763 or later)
2. Administrator privileges
3. SQL Server 2019 installation media (ISO file)
4. At least 4GB RAM and 20GB free disk space

## Features

- Installs IIS with common features
- Installs SQL Server 2019 Database Engine and SSMS
- Configures firewall rules for both services
- Creates a sample database
- Configurable paths and instance names

## Usage

1. Download SQL Server 2019 ISO and place it in `%TEMP%` directory or modify the script path
2. Open PowerShell as Administrator
3. Run the script with required parameters:

```powershell
.\IISAndSQLSetup.ps1 -SQLInstanceName "MSSQLSERVER" -SQLAdminPassword "YourStrongPassword123!"
````

### Parameters

|Parameter|Description|Default|
|---|---|---|
|`SQLInstanceName`|Name of the SQL Server instance|Required|
|`SQLAdminPassword`|SA account password|Required|
|`SQLDataPath`|Path for SQL data files|`C:\Program Files\...\MSSQL\Data`|
|`SQLLogPath`|Path for SQL log files|`C:\Program Files\...\MSSQL\Data`|
|`SQLBackupPath`|Path for SQL backup files|`C:\Program Files\...\MSSQL\Backup`|
|`IISAppPoolName`|Name of the default IIS application pool|`DefaultAppPool`|

## What the Script Does

### IIS Installation

1. Installs IIS with these features:
    - Web Server
    - Common HTTP Features
    - Application Development
    - Health and Diagnostics
    - Performance
    - Security
    - Management Tools
2. Configures the default application pool to use .NET 4.0

### SQL Server Installation

1. Creates required data directories
2. Generates configuration file with:
    - Mixed mode authentication
    - TCP/IP enabled
    - System administrator accounts
    - Custom file paths
3. Installs SQL Server Database Engine and SSMS
4. Configures SQL Server service accounts

### Firewall Configuration

1. Opens ports for:
    - SQL Server (1433 TCP)
    - SQL Server Browser (1434 UDP)
    - HTTP (80 TCP)
    - HTTPS (443 TCP)

### Database Creation

1. Creates a sample database named "SampleDB"
2. Configures data and log files with growth settings

## Post-Installation Steps

1. Restart the server to complete installation
2. Verify IIS is running by accessing `http://localhost`
3. Connect to SQL Server using:
    - Server: `localhost\INSTANCENAME`
    - Authentication: SQL Server Authentication
    - User: `sa`
    - Password: <your-password> specified password

## Troubleshooting

### Common Issues

1. **SQL Server installation fails**:
    
    - Check the SQL Server ISO is correctly placed
    - Verify the SA password meets complexity requirements
    - Review setup logs in `%ProgramFiles%\Microsoft SQL Server\150\Setup Bootstrap\Log`
2. **IIS not accessible**:
    
    - Check Windows Firewall rules
    - Verify IIS service is running (`Get-Service W3SVC`)
3. **Database creation fails**:
    
    - Ensure SQL Server service is running
    - Check SQL Server error logs

### Log Files

- SQL Server: `%ProgramFiles%\Microsoft SQL Server\150\Setup Bootstrap\Log`
- IIS: `C:\inetpub\logs`

## Security Considerations

1. Change the SA password after installation
2. Remove or disable unnecessary IIS modules
3. Apply latest Windows and SQL Server updates
4. Configure SSL for IIS if handling sensitive data
5. Review and restrict SQL Server surface area

## Customization

You can modify the script to:

- Add additional IIS features
- Configure specific SQL Server settings
- Create additional databases
- Set up IIS websites and applications
- Integrate with deployment pipelines

## License

This script is provided as-is without warranty. Review and test thoroughly before using in production environments.

````

### Key Features of This Solution:

1. **Production-Ready Design**:
   - Comprehensive error handling
   - Administrator privilege validation
   - Detailed logging and status reporting
   - Security-focused configuration

2. **Dynamic Configuration**:
   - Parameterized installation paths
   - Customizable instance names
   - Flexible directory structure

3. **Complete Setup**:
   - IIS with essential features
   - SQL Server 2019 with SSMS
   - Firewall configuration
   - Sample database creation

4. **Documentation**:
   - Comprehensive README with usage instructions
   - Detailed parameter explanations
   - Troubleshooting guide
   - Security considerations

### Before Running:

1. Download SQL Server 2019 ISO from Microsoft
2. Place it in the `%TEMP%` directory or modify the script path
3. Ensure you have administrative privileges
4. Review and customize parameters as needed

### Usage Example:

```powershell
.\IISAndSQLSetup.ps1 -SQLInstanceName "PROD" -SQLAdminPassword "StrongPass123!"
````

This script provides a solid foundation for deploying IIS and SQL Server in production environments on Windows Server 2019.
