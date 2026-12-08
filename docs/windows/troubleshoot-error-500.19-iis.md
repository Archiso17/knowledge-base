# Check if AspNetCoreModuleV2 is registered in IIS

## Root Cause Identified

The XML is perfectly valid. The problem is the handler references **`AspNetCoreModuleV2`**, which is almost certainly **not installed** on this IIS server. When IIS can't resolve a module referenced in `web.config`, it throws 500.19 / `0x8007000d`.

---

### Verify first

```powershell
# Check if AspNetCoreModuleV2 is registered in IIS
Get-WebConfiguration "system.webServer/globalModules" | 
    Select-Object -ExpandProperty Collection | 
    Where-Object { $_.name -like "*AspNetCore*" }
```

If this returns **nothing** → module is missing. That's your fix.

Also check what .NET version the app needs:

```powershell
# Run from the app directory
dotnet .\InfoDev.DematNepal.KYC.dll --version 2>$null
# Or check the runtimeconfig
Get-Content "E:\IIS\DPMSCLIENT\DPMS_BKR67\InfoDev.DematNepal.KYC.runtimeconfig.json"
```

---

### Fix — Install the ASP.NET Core Hosting Bundle

The Hosting Bundle installs both the .NET runtime **and** `AspNetCoreModuleV2` into IIS.

1. Find the required .NET version from `runtimeconfig.json` above
    
2. Download the matching Hosting Bundle:
    
    ```
    https://dotnet.microsoft.com/en-us/download/dotnet
    ```
    
    Pick your version → **Windows** → **Hosting Bundle**
    
3. Install it on the server, then restart IIS:
    
    ```powershell
    iisreset
    ```
    

---

### After installing, confirm the module registered

```powershell
Get-WebConfiguration "system.webServer/globalModules" | 
    Select-Object -ExpandProperty Collection | 
    Where-Object { $_.name -like "*AspNetCore*" }
```

Expected output:

```
name                  image
----                  -----
AspNetCoreModuleV2    C:\Program Files\IIS\Asp.Net Core Module\V2\aspnetcorev2.dll
```

Once that's present, the site should come up. If it still fails after that, the next suspect would be `dotnet` not being on the `PATH` for the IIS worker process — but start with the Hosting Bundle.

## Confirmed: Need .NET 9 Hosting Bundle

The app requires **.NET 9.0**. Quick check to see what's currently installed:

```powershell
dotnet --list-runtimes
```

Almost certainly nothing shows for `9.0`. Here's what to do:

---

### Install .NET 9 Hosting Bundle

**Download** (get this onto the server):

```
https://dotnet.microsoft.com/en-us/download/dotnet/9.0
```

→ **Windows** column → **Hosting Bundle**

Direct link (x64 Windows):

```
https://builds.dotnet.microsoft.com/dotnet/aspnetcore/Runtime/9.0.6/dotnet-hosting-9.0.6-win.exe
```

**Install silently if preferred:**

```powershell
.\dotnet-hosting-9.0.6-win.exe /install /quiet /norestart
```

**Then restart IIS:**

```powershell
iisreset
```

---

### Verify everything landed

```powershell
# Should now show 9.x runtimes
dotnet --list-runtimes

# Should show AspNetCoreModuleV2
Get-WebConfiguration "system.webServer/globalModules" | 
    Select-Object -ExpandProperty Collection | 
    Where-Object { $_.name -like "*AspNetCore*" }
```

After `iisreset`, hit `http://localhost:80/` again and the 500.19 should be gone. If it starts and you get a different error (500.30, 502.5, etc.), paste that — it would mean the module loaded but the app itself failed to start, which is a separate issue.
