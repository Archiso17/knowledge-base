# HuaWei Switches

Below is a “cheat‑sheet” of the most‑used commands for a Huawei CE12800 series carrier‑grade Ethernet switch.  
It is organized by the three main CLI modes (user view → system view → interface view) and grouped by function (basic system, VLAN/IP, ports, management, troubleshooting, etc.).

> Tip: All commands are case‑insensitive on the CE12800.  
> The prompt changes as you move through the modes:
> 
> - `<>` – _user view_ (login only)
> - `[ ]` – _system view_ (global configuration)
> - `<SwitchA-GigabitEthernet0/0/1>` – _interface view_

---

## 1️⃣ Entry / Exit of CLI Modes

|Mode|Command|Description|
|---|---|---|
|User view (`<>`)|`system-view`|Enter system view (global config).|
|System view (`[ ]`)|`quit`|Return to user view.|
|System view|`interface <type> <slot/port>`|Enter interface view (e.g., `interface GigabitEthernet 1/0/1`).|
|Interface view|`quit`|Return to system view.|
|Any mode|`help ?`|Show context‑sensitive help.|
|Any mode|`return`|Same as `quit`.|
|Any mode|`save`|Save running‑config to startup‑config.|
|Any mode|`display current-configuration`|Show the whole running config.|

---

## 2️⃣ Basic System / Device Commands

|Command|Purpose|
|---|---|
|`display version`|Show hardware / software version.|
|`display device`|Basic hardware summary (CPU, memory).|
|`display clock`|Current system time.|
|`clock timezone <zone> offset <+/-hh>`|Set time zone.|
|`sysname <name>`|Rename the switch (appears in prompt).|
|`description <text>`|Add a description to the device (system view).|
|`save`|Persist configuration to startup.cfg.|
|`reset saved-configuration`|Erase startup configuration.|
|`reboot`|Warm‑reboot the chassis.|

---

## 3️⃣ VLAN & Layer‑3 Interface Commands

### 3.1 VLAN Creation & Management

|Command|Description|
|---|---|
|`vlan batch <vlan-id1> <vlan-id2> …`|Create a range of VLANs at once.|
|`vlan <vlan-id>`|Enter VLAN view.|
|`description <text>`|Add description to a VLAN.|
|`quit`|Exit VLAN view.|
|`display vlan`|List all VLANs and their status.|
|`display vlan <vlan-id>`|Show detail of a single VLAN.|
|`undo vlan <vlan-id>`|Delete a VLAN.|

### 3.2 Layer‑3 Interface (Vlanif)

text

```
[SwitchA] interface Vlanif <vlan-id>
[SwitchA-Vlanif10] ip address <ip> <mask>
[SwitchA-Vlanif10] description <text>
[SwitchA-Vlanif10] quit
```

```
[SwitchA] interface Vlanif <vlan-id>
[SwitchA-Vlanif10] ip address <ip> <mask>
[SwitchA-Vlanif10] description <text>
[SwitchA-Vlanif10] quit
```

_If you need a routed interface_:

|Command|Explanation|
|---|---|
|`ip address <ip> <mask>`|Assign IPv4 address to Vlanif.|
|`undo ip address`|Remove the IP address.|
|`ipv6 address <ipv6>/<prefix>`|Assign IPv6.|
|`undo ipv6 address`|Remove IPv6.|

---

## 4️⃣ Port (Physical Interface) Commands

### 4.1 Basic Port Enabling / Disabling

text

```
[SwitchA] interface GigabitEthernet 1/0/1
[SwitchA-GigabitEthernet1/0/1] undo shutdown        // enable
[SwitchA-GigabitEthernet1/0/1] shutdown             // disable
```

```
[SwitchA] interface GigabitEthernet 1/0/1
[SwitchA-GigabitEthernet1/0/1] undo shutdown        // enable
[SwitchA-GigabitEthernet1/0/1] shutdown             // disable
```

### 4.2 Port Type (Layer‑2 vs Layer‑3)

|Command|Use|
|---|---|
|`port link-type access`|Port works as an access (single VLAN) port.|
|`port link-type trunk`|Port works as a trunk (multiple VLANs).|
|`port default vlan <vlan-id>`|Set the access VLAN.|
|`port trunk allow-pass vlan <vlan-list>`|VLANs permitted on a trunk (e.g., `1 10 20-30`).|
|`port trunk pvid <vlan-id>`|Set PVID for untagged frames.|
|`port hybrid untagged vlan <vlan-id>`|Hybrid port (both tagged & untagged).|
|`undo port link-type`|Return to default (access).|

### 4.3 Speed / Duplex / Flow Control

|Command|Example|
|---|---|
|`speed <10|100|
|`duplex <full|half|
|`flow-control {receive|send|
|`undo speed` / `undo duplex`|Reset to auto‑negotiation.|

### 4.4 Port Security (MAC‑binding)

text

```
[SwitchA-GigabitEthernet1/0/1] port security enable
[SwitchA-GigabitEthernet1/0/1] port security maximum <num>
[SwitchA-GigabitEthernet1/0/1] port security mac-address <mac> [static|sticky]
```

```
[SwitchA-GigabitEthernet1/0/1] port security enable
[SwitchA-GigabitEthernet1/0/1] port security maximum <num>
[SwitchA-GigabitEthernet1/0/1] port security mac-address <mac> [static|sticky]
```

---

## 5️⃣ Management Access (VTY / Console / Telnet / SSH)

### 5.1 VTY (Remote)

text

```
[SwitchA] user-interface vty 0 4          // five VTY lines: 0‑4
[SwitchA-ui-VTY0-4] authentication-mode local
[SwitchA-ui-VTY0-4] set authentication password cipher <pwd>
[SwitchA-ui-VTY0-4] idle-timeout 10        // minutes
[SwitchA-ui-VTY0-4] protocol ssh           // enable SSH
[SwitchA-ui-VTY0-4] quit
```

```
[SwitchA] user-interface vty 0 4          // five VTY lines: 0‑4
[SwitchA-ui-VTY0-4] authentication-mode local
[SwitchA-ui-VTY0-4] set authentication password cipher <pwd>
[SwitchA-ui-VTY0-4] idle-timeout 10        // minutes
[SwitchA-ui-VTY0-4] protocol ssh           // enable SSH
[SwitchA-ui-VTY0-4] quit
```

### 5.2 Local User Database

text

```
[SwitchA] local-user <username> class <class>
[SwitchA-luser-<username>] password cipher <pwd>
[SwitchA-luser-<username>] service-type ssh telnet
[SwitchA-luser-<username>] quit
```

```
[SwitchA] local-user <username> class <class>
[SwitchA-luser-<username>] password cipher <pwd>
[SwitchA-luser-<username>] service-type ssh telnet
[SwitchA-luser-<username>] quit
```

_Typical class definitions:_

|Class|Privilege|
|---|---|
|`admin`|`level 15` (full)|
|`read`|`level 1` (view only)|

### 5.3 Console / Aux

text

```
[SwitchA] user-interface console 0
[SwitchA-ui-console0] authentication-mode local
[SwitchA-ui-console0] set authentication password cipher <pwd>
[SwitchA-ui-console0] idle-timeout 5
```

```
[SwitchA] user-interface console 0
[SwitchA-ui-console0] authentication-mode local
[SwitchA-ui-console0] set authentication password cipher <pwd>
[SwitchA-ui-console0] idle-timeout 5
```

---

## 6️⃣ Common Show / Display (Troubleshooting) Commands

|Command|What It Shows|
|---|---|
|`display version`|HW/OS version, boot ROM, patch level.|
|`display device`|CPU, memory, temperature, fan status.|
|`display interface brief`|Status (up/down), link speed, protocol, description.|
|`display interface <type> <slot/port>`|Detailed counters, errors, flow‑control.|
|`display vlan`|VLAN list + ports membership.|
|`display mac-address`|MAC table (dynamic/static).|
|`display arp`|ARP table (IPv4).|
|`display ip routing-table`|Routing table (if L3 enabled).|
|`display ip interface brief`|Vlanif IP status.|
|`display cpu-usage`|CPU utilization (last 5, 1, 5 minutes).|
|`display memory`|Memory usage breakdown.|
|`display logbuffer`|System log (buffered).|
|`display aaa`|AAA config.|
|`display current-configuration`|Running config (full).|
|`display configuration`|Startup config (saved).|
|`display ospf neighbor`|OSPF (if enabled).|
|`ping <ip>` / `tracert <ip>`|Test reachability.|
|`display traffic-statistics`|Port‑level traffic counters.|
|`display ntp status`|NTP synchronization.|
|`display clock`|Current time.|

---

## 7️⃣ Basic Saving & Restoring

|Action|Commands|
|---|---|
|Save running config|`save` (or `save force`).|
|Load saved config after reboot|The switch auto‑loads `startup.cfg`.|
|Back‑up config to TFTP/FTP|`save tftp <tftp‑server> <filename>`|
|Restore config from TFTP|`startup saved-configuration tftp <tftp‑server> <filename>`|
|Reset to factory defaults|`reset saved-configuration` then `reboot`.|

---

## 8️⃣ Example: Quick “First‑Boot” Setup

text

```
<> system-view
[SwitchA] sysname CE12800-Core
[SwitchA] vlan batch 10 20 30
[SwitchA] interface Vlanif10
[SwitchA-Vlanif10] ip address 10.0.10.1 255.255.255.0
[SwitchA-Vlanif10] quit
[SwitchA] interface GigabitEthernet 1/0/1
[SwitchA-GigabitEthernet1/0/1] port link-type trunk
[SwitchA-GigabitEthernet1/0/1] port trunk allow-pass vlan 10 20 30
[SwitchA-GigabitEthernet1/0/1] undo shutdown
[SwitchA-GigabitEthernet1/0/1] quit
[SwitchA] user-interface vty 0 4
[SwitchA-ui-VTY0-4] authentication-mode local
[SwitchA-ui-VTY0-4] protocol ssh
[SwitchA-ui-VTY0-4] quit
[SwitchA] local-user admin class super
[SwitchA-luser-admin] password cipher SuperSecret123
[SwitchA-luser-admin] service-type ssh telnet
[SwitchA-luser-admin] quit
[SwitchA] save
```

```
<> system-view
[SwitchA] sysname CE12800-Core
[SwitchA] vlan batch 10 20 30
[SwitchA] interface Vlanif10
[SwitchA-Vlanif10] ip address 10.0.10.1 255.255.255.0
[SwitchA-Vlanif10] quit
[SwitchA] interface GigabitEthernet 1/0/1
[SwitchA-GigabitEthernet1/0/1] port link-type trunk
[SwitchA-GigabitEthernet1/0/1] port trunk allow-pass vlan 10 20 30
[SwitchA-GigabitEthernet1/0/1] undo shutdown
[SwitchA-GigabitEthernet1/0/1] quit
[SwitchA] user-interface vty 0 4
[SwitchA-ui-VTY0-4] authentication-mode local
[SwitchA-ui-VTY0-4] protocol ssh
[SwitchA-ui-VTY0-4] quit
[SwitchA] local-user admin class super
[SwitchA-luser-admin] password cipher SuperSecret123
[SwitchA-luser-admin] service-type ssh telnet
[SwitchA-luser-admin] quit
[SwitchA] save
```

Result:

- Switch is named CE12800-Core.
- VLANs 10/20/30 exist, VLAN10 has L3 IP `10.0.10.1/24`.
- Port 1/0/1 is a trunk carrying those VLANs and is up.
- SSH/VTY access enabled with local user admin.

---

## 9️⃣ Handy Reference Tables

### 9.1 Prompt Symbols

|Prompt|Mode|
|---|---|
|`<>`|User view (login)|
|`[ ]`|System view (global config)|
|`<SwitchA-GigabitEthernet1/0/1>`|Interface view|
|`<SwitchA-Vlanif10>`|VLANIF view|
|`<SwitchA-ui-VTY0-4>`|VTY view|
|`<SwitchA-luser- admin>`|Local‑user view|

### 9.2 Common “undo” Prefix

Most configuration commands can be removed by prefixing them with `undo`.

|Config command|Undo command|
|---|---|
|`sysname CE12800-Core`|`undo sysname`|
|`vlan 20`|`undo vlan 20`|
|`interface GigabitEthernet 1/0/1` → `port link-type trunk`|`undo port link-type`|
|`ip address 10.0.10.1 255.255.255.0` (Vlanif)|`undo ip address`|
|`user-interface vty 0 4` → `protocol ssh`|`undo protocol ssh`|

---

## 10️⃣ Where to Find Official Docs

- Huawei TechSupport: `https://support.huawei.com/enterprise/en/` – search “CE12800 Switch Configuration Guide”.
- Command Reference Manual (CE12800 V100R001) – PDF contains _every_ command with syntax and examples.
- eNSP & iMaster NCE‑F – simulation/management tools for practice.

---

### TL;DR – The “Cheat‑Sheet” at a Glance

|Category|Core Commands|
|---|---|
|System|`display version`, `sysname`, `clock timezone`, `save`|
|VLAN|`vlan batch …`, `vlan <id>`, `display vlan`|
|Layer‑3|`interface Vlanif <id>`, `ip address …`|
|Ports|`interface GigabitEthernet x/y/z`, `port link-type access|
|Management|`user-interface vty 0 4`, `local-user <name> class super`, `protocol ssh`, `authentication-mode local`|
|Show|`display interface brief`, `display mac-address`, `display cpu-usage`, `display arp`, `ping/tracert`|
|Save/Backup|`save`, `save tftp …`, `reset saved-configuration`|

Use this list as a starting point when you first power‑up a CE12800 or when you need a quick reminder of the most common commands. For any advanced feature (MPLS, L2VPN, OSPF, BGP, QinQ, etc.) refer to the full Huawei CE12800 Configuration Guide. Happy switching!
