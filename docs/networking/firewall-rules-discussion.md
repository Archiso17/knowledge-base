# Firewall Rules Discussion

Let’s design the firewall rules for your scenario step-by-step, clarifying intra-zone/inter-zone behavior, rule precedence, and the implicit "Drop All" rule.

---

### **Network Setup Recap**
- **Office A (Head Office)**:  
  - **LAN Network**: `192.168.10.0/24`  
  - **Dark Fiber (VPN) Interface**: `1.1.1.1` in **WAN zone**.  
- **Office B (Branch Office)**:  
  - **LAN Networks**: `192.168.0.0/16` and `192.168.1.0/24`  
  - **Dark Fiber (VPN) Interface**: `1.1.1.3` in **WAN zone**.  
- **IPSec VPN**: Established between `1.1.1.1` (A) and `1.1.1.3` (B), allowing LAN-to-LAN communication.

---

### **Key Concepts for Your Setup**
1. **Zones in Sophos XG**:  
   - **WAN Zone**: Contains the dark fiber interface (`1.1.1.1` in A, `1.1.1.3` in B).  
   - **LAN Zone**: Contains the local LAN networks (`192.168.10.0/24` in A, `192.168.0.0/16` and `192.168.1.0/24` in B).  
   - **Intra-Zone Traffic**:  
     - Within the **LAN zone** (e.g., `192.168.10.0/24` to `192.168.10.0/24`) is allowed by default.  
     - Within the **WAN zone** (e.g., `1.1.1.1` to `1.1.1.3`) is blocked by default.  
   - **Inter-Zone Traffic**:  
     - Traffic between **LAN** and **WAN** zones (e.g., Office A’s LAN to Office B’s LAN over VPN) is **blocked by default** and requires explicit firewall rules.  

2. **Implicit "Drop All" Rule**:  
   - Blocks all traffic not explicitly allowed by your rules, including inter-zone traffic.  

---

### **Firewall Rules for Office A**
To allow Office A’s LAN (`192.168.10.0/24`) to access Office B’s LAN (`192.168.0.0/16` and `192.168.1.0/24`):

#### **Step 1: Define Address Objects**
1. **Office A**:  
   - **LAN_A**: `192.168.10.0/24`  
2. **Office B**:  
   - **LAN_B1**: `192.168.0.0/16`  
   - **LAN_B2**: `192.168.1.0/24`  

---

#### **Step 2: Create Firewall Rules**
##### **Rule 1: Allow Office A’s LAN to Office B’s LAN over VPN**
- **Source Zone**: `LAN` (Office A’s LAN).  
- **Source**: `LAN_A (192.168.10.0/24)`  
- **Destination Zone**: `WAN` (VPN interface).  
- **Destination**: `LAN_B1 (192.168.0.0/16)` **and** `LAN_B2 (192.168.1.0/24)`  
- **Services**: `Any` (or restrict to specific services like HTTP, SSH, etc.).  
- **Action**: `Allow`  
- **Logging**: Enable for troubleshooting.  
- **Description**: "Allow Office A LAN to Office B LAN over VPN."  

##### **Rule 2: Allow Return Traffic from Office B to Office A**
- **Source Zone**: `WAN` (VPN interface).  
- **Source**: `LAN_B1` and `LAN_B2`  
- **Destination Zone**: `LAN` (Office A’s LAN).  
- **Destination**: `LAN_A (192.168.10.0/24)`  
- **Services**: `Any` (match the services in Rule 1).  
- **Action**: `Allow`  
- **Logging**: Enable.  
- **Description**: "Allow return traffic from Office B to Office A."  

---

### **Rule Order and Precedence**
1. **Rule 1** (Allow A → B) and **Rule 2** (Allow B → A) must be placed **above any deny rules**.  
2. The implicit **"Drop All" rule** at the end will block all other traffic (e.g., unauthorized inter-zone traffic).  

---

### **Example Rule List for Office A**
1. **Rule 1**: Allow `LAN_A` → `LAN_B1/LAN_B2` over WAN.  
2. **Rule 2**: Allow `LAN_B1/LAN_B2` → `LAN_A` over WAN.  
3. **(Optional) Rule 3**: Deny all other WAN traffic with logging.  

---

### **Critical Notes**
1. **VPN Configuration**:  
   - Ensure the IPSec VPN is configured to route traffic between `192.168.10.0/24` (A) and `192.168.0.0/16`, `192.168.1.0/24` (B).  
   - The VPN alone does **not** bypass firewall rules—explicit allow rules are required.  

2. **Zone Behavior**:  
   - Traffic from Office A’s LAN (`LAN` zone) to Office B’s LAN (via `WAN` zone) is **inter-zone** and blocked by default.  
   - Without Rules 1 and 2, the implicit "Drop All" rule will block this traffic.  

3. **Testing Connectivity**:  
   - From Office A, ping `192.168.0.1` (B’s LAN).  
   - Check firewall logs for blocked traffic if connectivity fails.  

---

### **Troubleshooting Tips**
- **Check Zones**: Confirm that the LAN interface is in the `LAN` zone and the dark fiber interface is in the `WAN` zone.  
- **Verify VPN Status**: Ensure the IPSec tunnel is active in **VPN > IPsec Tunnels**.  
- **Packet Capture**: Use **Tools > Packet Capture** to trace traffic flow.  

---

### **Summary**
- **Rules Needed**: Two rules (allow A→B and B→A) to permit inter-zone VPN traffic.  
- **Zone Configuration**: LAN-to-WAN traffic is blocked by default.  
- **Implicit Deny**: The hidden "Drop All" rule enforces security for unmatched traffic.  

Let me know if you need help configuring the VPN or firewall rules in the Sophos XG GUI!
