# Installing Msi Package Using Powershell

```powershell
$process = Start-Process msiexec.exe `
    -ArgumentList '/i "C:\Path\To\Installer.msi" ALLUSERS=1 /qn' `
    -Wait -PassThru

$process.ExitCode
```
