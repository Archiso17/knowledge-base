# Connectivity Issue

The **`cache <redirected>`** message in the output of `ip route get 192.168.35.35` indicates that your server (`192.168.25.95`) is receiving **ICMP redirects** from a router or gateway. This is a common cause of intermittent connectivity issues. Let’s break down the problem and how to fix it.

---

### **What Does "Redirected" Mean?**
- **ICMP Redirects** occur when a router (e.g., your default gateway) detects that your server (`25.95`) is using a suboptimal route to reach `192.168.35.35`.
- The router sends an ICMP redirect message to your server, telling it to use a **more direct path** (e.g., a different gateway or interface) for the destination `192.168.35.35`.
- The `expires 115sec` means the redirect is cached temporarily and will expire after 115 seconds, leading to intermittent behavior.

---

### **Why This Happens Only on 25.95**
The working server (`25.101`) does not show this issue because:
- It might have a **direct route** to `192.168.35.0/24` (no redirects needed).
- Its firewall or kernel settings might **ignore ICMP redirects**.
- The network path from `25.101` to `35.35` is optimal, so no redirect is triggered.

---

### **Troubleshooting Steps**

#### 1. **Check Routes on 25.95**
   Compare the routing tables of `25.95` and `25.101`:
   ```bash
   ip route show
   ```
   Look for differences in:
   - The default gateway.
   - Specific routes to `192.168.35.0/24`.

   If `25.95` lacks a direct route to `192.168.35.0/24`, it will use the default gateway, triggering redirects.

---

#### 2. **Verify ICMP Redirects**
   - Check if ICMP redirects are **enabled** on `25.95`:
     ```bash
     sysctl net.ipv4.conf.all.accept_redirects
     sysctl net.ipv4.conf.eth0.accept_redirects  # Replace "eth0" with your interface
     ```
     If the value is `1`, the server accepts ICMP redirects (this is often insecure and unnecessary in controlled networks).

   - **Disable ICMP Redirects** (temporarily):
     ```bash
     sysctl -w net.ipv4.conf.all.accept_redirects=0
     sysctl -w net.ipv4.conf.eth0.accept_redirects=0
     ```
     If this fixes the issue, make it permanent:
     ```bash
     echo "net.ipv4.conf.all.accept_redirects=0" >> /etc/sysctl.conf
     echo "net.ipv4.conf.eth0.accept_redirects=0" >> /etc/sysctl.conf
     sysctl -p
     ```

---

#### 3. **Identify the Source of Redirects**
   Run `tcpdump` to capture ICMP redirect messages:
   ```bash
   tcpdump -i eth0 icmp and "icmp[0] == 5" -n
   ```
   This will show which gateway/router is sending redirects (e.g., `192.168.25.1`).

---

#### 4. **Fix Routing Asymmetry**
   If the router (`192.168.25.1`) is sending redirects, it means:
   - The server (`25.95`) is using the router to reach `192.168.35.35`, but the router knows a **direct path exists** (e.g., the two subnets `25.x` and `35.x` are on the same VLAN/broadcast domain).
   - Add a **direct route** on `25.95` to bypass the gateway:
     ```bash
     ip route add 192.168.35.0/24 dev eth0  # Replace "eth0" with your interface
     ```
     Make it permanent:
     ```bash
     echo "192.168.35.0/24 dev eth0" >> /etc/sysconfig/network-scripts/route-eth0
     systemctl restart network
     ```

---

#### 5. **Check Network Topology**
   - Ensure subnets `192.168.25.0/24` and `192.168.35.0/24` are **layer-2 adjacent** (no router needed). If they are, ICMP redirects are unnecessary and indicate a misconfiguration.
   - If they are separate subnets, verify that the gateway/router has proper routes between them.

---

#### 6. **Compare ARP Entries**
   Check the ARP entry for `192.168.35.35` on both servers:
   ```bash
   arp -n | grep 192.168.35.35
   ```
   If `25.95` has an incomplete or incorrect MAC address for `35.35`, clear the ARP cache:
   ```bash
   ip neigh flush 192.168.35.35
   ```

---

### **Final Fix**
1. **Disable ICMP redirect acceptance** on `25.95` (as shown in Step 2).
2. **Add a direct route** to `192.168.35.0/24` (as in Step 4).
3. Verify with `ip route get 192.168.35.35` — it should now show `cache` (not `redirected`).

---

### **If the Issue Persists**
- Check for **duplicate IP addresses** or **rogue DHCP servers** in your network.
- Test with a static ARP entry for `192.168.35.35`:
  ```bash
  ip neigh replace 192.168.35.35 lladdr <MAC_ADDRESS> dev eth0 nud permanent
  ```
- Replace `eth0` or the default gateway’s network cable/switch port (hardware issues can cause redirects).

Let me know if you need further help!

Ah, this context clarifies the issue! If **`192.168.35.35`** is a VM on the **`192.168.35.0/24`** network (not a gateway), but your host is on the **`192.168.25.0/24`** subnet (`192.168.25.95`), here's why the first route fails and the fix:

---

### **Why the First Route Fails:**
- **Host Subnet**: Your host is on `192.168.25.95` (`192.168.25.0/24`). 
- **Destination VM**: `192.168.35.35` is on `192.168.35.0/24`.
- **Invalid Gateway**: The route `192.168.35.35 via 192.168.35.35` assumes the destination VM (`192.168.35.35`) is directly reachable from your host’s subnet (`192.168.25.0/24`), which is **not true**.
  - The host cannot send traffic directly to `192.168.35.35` because it’s on a different subnet (`35.0/24` vs `25.0/24`).
  - The host will try ARP resolution for `192.168.35.35` on its local network (`25.0/24`), but no device on `25.0/24` has that IP, so ARP fails → no connectivity.

---

### **Why the Second Route Works:**
- **Valid Gateway**: `192.168.35.105 via 192.168.25.1` uses a gateway (`192.168.25.1`) on the **same subnet** as your host (`25.0/24`).
  - The host can reach `192.168.25.1` directly.
  - The gateway (`192.168.25.1`) is presumably configured to route traffic to the `35.0/24` network.

---

### **Solution: Route Traffic Through a Valid Gateway**
To reach `192.168.35.35` (VM on `35.0/24`), your host must use the **gateway of its own subnet** (`192.168.25.1`) to forward traffic to the `35.0/24` network. 

#### Step 1: Delete the Invalid Route
```bash
sudo ip route del 192.168.35.35 via 192.168.35.35 dev ens192
```

#### Step 2: Add a Correct Route
Use the gateway `192.168.25.1` (on your host’s subnet) to reach `192.168.35.35`:
```bash
sudo ip route add 192.168.35.35 via 192.168.25.1 dev ens192
```

---

### **Why This Works:**
1. **Host Subnet Compliance**: The gateway `192.168.25.1` is on the same subnet as your host (`25.0/24`), so your host can communicate with it.
2. **Gateway Responsibility**: The gateway (`192.168.25.1`) must be configured to route traffic to the `35.0/24` network (e.g., via static routes or a router connecting the two subnets).
3. **Return Traffic**: Ensure the VM (`192.168.35.35`) has a route back to `192.168.25.0/24` via its own gateway (e.g., `192.168.35.1`).

---

### **Key Checks:**
1. **Gateway Configuration**: Verify that `192.168.25.1` is set up to route traffic between `25.0/24` and `35.0/24`.
2. **Firewalls**: Ensure no firewall on `192.168.25.1` or `192.168.35.35` is blocking traffic.
3. **VM Connectivity**: Confirm the VM `192.168.35.35` can reach `192.168.25.1` (its default gateway).

---

### **Diagram:**
```
Your Host (25.95/24) → Gateway (25.1/24) → Router/Firewall → VM (35.35/24)
``` 
Traffic flows through the gateway (`25.1`) to reach the remote subnet (`35.0/24`).
