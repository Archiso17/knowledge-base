# Sophos Migration

### **Sophos SG 310 to XGS 2100 Migration Checklist**  
This checklist ensures a smooth transition while minimizing downtime and risks. Follow these steps in order:

---

### **Phase 1: Pre-Migration Preparation**  
**1. Verify Compatibility and Requirements**  
- Confirm SG 310 is running **UTM v9.7+** (minimum for migration tool compatibility).  
- Ensure XGS 2100 is on **SFOS v19.0+** (latest recommended).  
- Check [Sophos Migration Guide](https://docs.sophos.com/nsg/sophos-firewall/19.0/Help/en-us/webhelp/onlinehelp/AdministratorHelp/BackupRestore/MigrateFromUTM/index.html) for deprecated features (e.g., certain VPNs, web filtering exceptions).  

**2. Backup Existing Configuration**  
- Export SG 310 config: **Admin > Backup & Restore > Full Backup** (include certificates/keys).  
- Note custom scripts, DHCP reservations, and non-standard settings (e.g., QoS, traffic shaping).  

**3. Audit Current Setup**  
- Document:  
  - Network topology (IPs, VLANs, interfaces).  
  - Firewall rules, NAT policies, and security policies.  
  - VPN configurations (IPsec, SSL VPN, third-party integrations).  
  - Certificates (SSL/TLS, CA, user certificates).  
- Identify legacy features needing manual reconfiguration (e.g., L2TP VPN, PPPoE).  

**4. Prepare XGS 2100**  
- Update XGS 2100 to the latest SFOS firmware.  
- Reset to factory defaults (optional, but recommended for clean migration).  
- Configure basic network settings (e.g., WAN/LAN IPs, admin access).  

**5. Lab Testing**  
- Use the Sophos Migration Tool to import SG 310 backup into XGS 2100 in a lab environment.  
- Validate:  
  - Firewall rules and NAT policies.  
  - VPN connectivity (site-to-site, client VPN).  
  - Web filtering, IPS, and application control.  
- Address gaps in migrated policies (e.g., unsupported features).  

**6. Plan Cutover**  
- Schedule downtime during low-usage hours.  
- Prepare a rollback plan (e.g., revert to SG 310 if critical issues arise).  

---

### **Phase 2: Migration Execution**  
**1. Deploy XGS 2100**  
- Physically install XGS 2100 in parallel to SG 310 (avoid disrupting the live network).  
- Use the Migration Tool to import the SG 310 backup into XGS 2100.  
- Manually reconfigure unsupported settings (e.g., custom DNS, DHCP options).  

**2. Validate Configuration**  
- Verify interfaces (WAN/LAN/VLAN assignments).  
- Confirm licenses (UTM, VPN, etc.) are activated on XGS 2100.  
- Test basic connectivity (ping internal/external hosts).  

**3. Cutover**  
- Disable SG 310’s DHCP server (if applicable).  
- Swap network cables to XGS 2100.  
- Update DHCP scopes (if firewall IP changes).  
- Update DNS records (e.g., public IP for inbound services).  

**4. Test Critical Services**  
- **VPNs**: Test site-to-site and remote access.  
- **Web Filtering**: Verify policies block/allow correctly.  
- **Email & Traffic Policies**: Confirm SMTP, HTTP/HTTPS traffic flows.  
- **HA/Cluster**: Test failover (if applicable).  

---

### **Phase 3: Post-Migration Finalization**  
**1. Monitor Performance**  
- Check CPU/memory usage on XGS 2100 for 48 hours.  
- Review logs for dropped traffic or policy violations.  

**2. Verify Security Services**  
- Ensure ATP, IPS, and anti-malware are operational.  
- Confirm scheduled updates (AV/IPS databases).  

**3. Update Documentation**  
- Record XGS 2100’s configuration details.  
- Note changes made during migration.  

**4. Decommission SG 310**  
- Factory-reset the device.  
- Remove from network and update asset inventory.  

**5. Support and Maintenance**  
- Register XGS 2100 with Sophos Central (if used).  
- Update support contracts with new appliance details.  

---

### **Key Tools/Resources**  
- **Sophos Migration Tool**: [Download Link](https://www.sophos.com/en-us/support/downloads/migration-tool)  
- **SFOS Documentation**: [XGS 2100 Guides](https://docs.sophos.com/nsg/sophos-firewall/19.0/Help/en-us/webhelp/onlinehelp/AdministratorHelp/index.html)  
- **Sophos Community Forum**: For troubleshooting migration issues.  

### **Common Pitfalls**  
- **VPN Issues**: Recreate unsupported VPNs manually (e.g., L2TP).  
- **DHCP Conflicts**: Ensure old SG 310 is offline to prevent IP conflicts.  
- **Certificate Errors**: Reimport custom SSL certificates post-migration.  

By following this checklist, you’ll ensure minimal disruption and a fully functional XGS 2100 deployment.
