# Sophos XG Firewall Rule Implementation Guide

Here’s a consolidated markdown summary of our conversation to date. You can save this as a `.md` file for future reference:

---

```markdown
# Sophos XG Firewall Rule Implementation Guide

## **Scenario Overview**
- **Network Segments**:
  - **Office A (Head Office)**:
    - LAN: `192.168.10.0/24`
    - Dark Fiber (VPN) Interface: `1.1.1.1` (WAN zone).
  - **Office B (Branch Office)**:
    - LAN: `192.168.0.0/16` and `192.168.1.0/24`
    - Dark Fiber (VPN) Interface: `1.1.1.3` (WAN zone).
- **IPSec VPN**: Connects Office A and B over a dark fiber link, allowing LAN-to-LAN communication.

---

## **Key Concepts**

### 1. **Default Firewall Behavior**
- **Implicit "Drop All" Rule**: Blocks all traffic not explicitly allowed by firewall rules.
- **Intra-Zone vs. Inter-Zone**:
  - **Intra-Zone**: Traffic within the same zone (e.g., LAN → LAN) is allowed by default if the zone permits it.
  - **Inter-Zone**: Traffic between zones (e.g., LAN → WAN) is blocked by default.

### 2. **Zones**
- **LAN Zone**: Contains local LAN networks.
- **WAN Zone**: Contains external interfaces (e.g., VPN/dark fiber interfaces).

---

## **Firewall Rules for Office A**

### **Step 1: Address Objects**
Define address objects in **Objects > Addresses**:
```markdown
- **Office A**:
  - Name: `LAN_A`, IP: `192.168.10.0/24`
- **Office B**:
  - Name: `LAN_B1`, IP: `192.168.0.0/16`
  - Name: `LAN_B2`, IP: `192.168.1.0/24`
```

### **Step 2: Firewall Rules**
Create rules in **Firewall > Add Firewall Rule**:

#### **Rule 1: Allow Office A → Office B**
```markdown
- **Action**: Allow
- **Source Zones**: `LAN`
- **Source Networks**: `LAN_A`
- **Destination Zones**: `WAN`
- **Destination Networks**: `LAN_B1`, `LAN_B2`
- **Services**: `Any` (or restrict to specific ports)
- **Logging**: Enabled
- **Description**: "Allow Office A LAN to Office B LAN over VPN."
```

#### **Rule 2: Allow Office B → Office A (Return Traffic)**
```markdown
- **Action**: Allow
- **Source Zones**: `WAN`
- **Source Networks**: `LAN_B1`, `LAN_B2`
- **Destination Zones**: `LAN`
- **Destination Networks**: `LAN_A`
- **Services**: `Any` (match Rule 1)
- **Logging**: Enabled
- **Description**: "Allow return traffic from Office B to Office A."
```

### **Rule Order**
1. Rule 1 (Allow A → B)
2. Rule 2 (Allow B → A)
3. (Optional) Explicit deny rules for logging.

---

## **Handling Overlapping Networks**
- If `192.168.0.0/16` includes `192.168.1.0/24`:
  - Use explicit deny rules to block unintended access:
    ```markdown
    - **Deny Group_A to Network B**:
      - Source: `Group_A`, Destination: `LAN_B1/LAN_B2`, Action: Deny
    - **Deny Group_B to Network A**:
      - Source: `Group_B`, Destination: `LAN_A`, Action: Deny
    ```

---

## **Zone Configuration**
- **Intra-Zone Traffic**:
  - Configure in **Configure > Zones**:
    - Allow/Block intra-zone traffic for granular control.
- **Inter-Zone Traffic**:
  - Always requires explicit allow rules.

---

## **Testing & Validation**
1. **VPN Status**: Confirm IPSec tunnel is active (**VPN > IPsec Tunnels**).
2. **Ping Test**: From Office A, ping `192.168.0.1` (Office B’s LAN).
3. **Logs**: Check **Logs & Reports > Firewall** for blocked/allowed traffic.

---

## **Troubleshooting**
- **Common Issues**:
  - Traffic blocked by implicit "Drop All" rule: Add explicit allow rules.
  - Zone misconfiguration: Verify interfaces are assigned to correct zones.
- **Tools**:
  - **Packet Capture**: Use **Tools > Packet Capture**.
  - **Diagnostics**: Check **Support > Diagnostics**.

---

## **Summary**
- **Rules Required**: Two rules for bidirectional LAN access over VPN.
- **Default Behavior**: Inter-zone traffic blocked unless explicitly allowed.
- **Implicit Deny**: The hidden "Drop All" rule enforces security for unmatched traffic.
```

---

You can save this as `Sophos_XG_Firewall_Setup.md`. Let me know if you need further refinements! 😊
