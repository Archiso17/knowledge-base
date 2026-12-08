# Smb Signing Commands

client commands:
	net stop workstation
	net start workstation
	Set-SmbClientConfiguration -EnableSecuritySignature $false     -   to disable
	Set-SmbClientConfiguration -RequireSecuritySignature $false    -    to disable
	Get-SmbClientConfiguration

Server Commands:
	Get-SmbServerConfiguration
	Restart-Service -Name LanmanServer -Force
	Set-SmbServerConfiguration -RequireSecuritySignature $false
	Set-SmbServerConfiguration -EnableSecuritySignature $false
