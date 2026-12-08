# NAT And Firewall Rules

To allow external access to your internal web server (192.168.25.10:80) through a Sophos Firewall, follow these steps:

---

### **Step 1: Create a Port Forwarding (DNAT) Rule**
This redirects external traffic to your internal server.

1. **Log in** to the Sophos Firewall Admin Console.
2. Navigate to **Rules and Policies > NAT Rules**.
3. Click **Add** to create a new NAT rule:
   - **Rule Type**: DNAT
   - **Name**: e.g., "WebServer_Port80_Forward"
   - **Source Zone**: WAN
   - **Destination Zone**: LAN
   - **Destination Interface**: Your WAN interface (e.g., "WANPort")
   - **Original Destination**: Your firewall's public IP.
   - **Original Service**: `HTTP (TCP/80)`
   - **Translated Destination**: `192.168.25.10` (internal server IP).
   - **Translated Service**: `Original` (port 80 remains the same).

---

### **Step 2: Create a Firewall Rule**
Allow incoming traffic from the internet to your web server.

1. Go to **Rules and Policies > Firewall Rules**.
2. Click **Add Firewall Rule**:
   - **Name**: e.g., "Allow_WAN_to_WebServer"
   - **Source Zone**: WAN
   - **Destination Zone**: LAN
   - **Source Networks**: `Any` (or restrict to specific IPs if needed).
   - **Destination Networks**: `192.168.25.10`
   - **Services**: `HTTP (TCP/80)`
   - **Action**: `Allow`.
3. Place this rule **above** any "Deny" rules in the list.

---

### **Step 3: Verify the Configuration**
1. **Test internally**: Ensure the web server is accessible locally via `http://192.168.25.10`.
2. **Test externally**: Use the firewall’s public IP in a browser (e.g., `http://<public-ip>`).
   - If using a domain, ensure DNS points to your public IP.

---

### **Optional Adjustments**
- **Custom External Port**: If your ISP blocks port 80, forward a different port (e.g., 8080) to internal port 80. Update the NAT rule's **Original Service** to the custom port.
- **HTTPS**: For SSL, repeat the steps for port 443 and ensure the server has an SSL certificate.
- **Dynamic DNS**: If your public IP changes, configure a DDNS service (e.g., Sophos DDNS).

---

### **Security Recommendations**
1. **Restrict Access**: Limit the firewall rule’s **Source Networks** to specific IP ranges if possible.
2. **Enable HTTPS**: Use Let’s Encrypt or a certificate for encrypted traffic.
3. **Enable Intrusion Prevention**: Go to **Protect > Intrusion Prevention** and apply policies to the rule.
4. **Monitor Logs**: Check **Logs & Reports > Firewall Logs** for traffic issues.

---

### **Example Configuration Summary**
| **NAT Rule**                | **Firewall Rule**           |
|------------------------------|-----------------------------|
| DNAT from WAN:80 → 192.168.25.10:80 | Allow WAN → LAN to 192.168.25.10:80 |

Let me know if you need further clarification! 🔒
