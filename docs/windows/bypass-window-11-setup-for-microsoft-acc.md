
1. SHIFT + FN + f10
2. command prompt : start ms-cxh:localonly

# bypass the network wifi connection setup

`oobe\bypassnro`

AD Domain join:
```ps1
sysdm.cpl
```

---

## 1️⃣ Control‑Panel applets – _.cpl_

|Command (type in Run)|What it opens|Description|
|---|---|---|
|`access.cpl`|Ease of Access Center|Central place for accessibility options22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`timedate.cpl`|Date & Time (main tab)|Change clock, time‑zone, regional settings22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`timedate.cpl,,1`|Date & Time – Additional Clocks|Add extra clocks for other time‑zones22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`desk.cpl`|Desktop Icon Settings|Show/hide desktop icons22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`desk.cpl,,1`|Screen Saver Settings|Choose and configure a screen saver23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`hdwwiz.cpl`|Device Manager (legacy)|Older wizard for adding hardware22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`joy.cpl`|Game Controllers|Calibrate and test gamepads/joysticks22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`appwiz.cpl`|Programs & Features|Uninstall or change installed programs22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`irprops.cpl`|Infrared|Configure infrared devices (if present)22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`inetcpl.cpl`|Internet Properties (General)|Proxy, security, privacy, advanced settings22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`main.cpl`|Mouse Properties|Buttons, pointers, wheel, hardware tabs22(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`ncpa.cpl`|Network Connections|View/adapt adapters, enable/disable NICs23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`netsetup.cpl`|Network Setup Wizard|First‑time network‑setup helper23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`odbccp32.cpl`|ODBC Data Source Administrator|Manage ODBC drivers & DSNs23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`telephon.cpl`|Phone & Modem|Configure dial‑up, fax, and modem devices23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`powercfg.cpl`|Power Options|Choose power plans, sleep/hibernate settings23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`mmsys.cpl`|Sound (Playback/Recording)|Set default playback, recording devices, system sounds23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`wscui.cpl`|Security & Maintenance|View security alerts, maintenance tasks23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`intl.cpl`|Region (Formats)|Change calendar, locale, language‑format settings23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|
|`sticpl.cpl`|Scanners & Cameras|Install and manage scanner/camera devices23(https://www.msftnext.com/windows-11-control-panel-commands-for-win-r-dialog/ "www.msftnext.com")|

---

## 2️⃣ MMC snap‑ins – _.msc_

|Command (type in Run)|Console|What it opens|
|---|---|---|
|`azman.msc`|Authorization Manager|Manage authorisation stores|
|`certlm.msc`|Certificates (Local Computer)|View computer‑level certificates|
|`certmgr.msc`|Certificates (Current User)|View user‑level certificates|
|`comexp.msc`|Component Services|Service COM+ and DCOM configuration|
|`compmgmt.msc`|Computer Management|Unified view of System Tools, Storage, Services|
|`devmgmt.msc`|Device Manager|Manage hardware devices|
|`diskmgmt.msc`|Disk Management|Partition, format, and assign disks|
|`eventvwr.msc`|Event Viewer|View system, security, application logs|
|`fsmgmt.msc`|Shared Folders|Open/close shared folders, sessions, files|
|`gpedit.msc`|Group Policy Editor|Edit local Group Policy|
|`lusrmgr.msc`|Local Users & Groups|Create/delete local accounts & groups|
|`perfmon.msc`|Performance Monitor|Real‑time performance counters|
|`printmanagement.msc`|Print Management|Manage printers, drivers, ports|
|`rsop.msc`|Resultant Set of Policies|Show applied Group‑Policy settings|
|`secpol.msc`|Local Security Policy|Edit security options (account, audit, etc.)|
|`services.msc`|Services|Start/stop/disable Windows services|
|`taskschd.msc`|Task Scheduler|Create and manage scheduled tasks|
|`tpm.msc`|TPM Management|Configure Trusted Platform Module|
|`wf.msc`|Windows Firewall with Advanced Security|Advanced firewall rules|
|`wmimgmt.msc`|WMI Management|Manage Windows Management Instrumentation|
|`sysdm.cpl`|Advanced System Settings|Remote Desktop, env. variables, performance (also a _.cpl_)21(https://www.computermasters.it/msc-cpl/ "www.computermasters.it")|

---
