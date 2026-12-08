# Setup Static Ip Using Netplan

To configure a static IP address on Ubuntu, you can use Netplan, which is the default network configuration tool for Ubuntu 18.04 and later.

## Using Netplan

1. **Find your network interface name:**

```bash
ip link show
```

Look for your network interface (usually something like `eth0`, `enp0s3`, or `wlp2s0` for wireless).

2. **Edit the Netplan configuration file:**

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

3. **Configure the static IP:** Here's an example configuration:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:  # Replace with your interface name
      dhcp4: false
      addresses:
        - 192.168.1.100/24  # Your desired static IP/subnet
      gateway4: 192.168.1.1  # Your router's IP
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
```

4. **Apply the configuration:**

```bash
sudo netplan apply
```

5. **Verify the configuration:**

```bash
ip addr show
```

## For wireless connections:

If you're configuring WiFi, the structure is slightly different:

```yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlp2s0:  # Replace with your wireless interface
      dhcp4: false
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses:
          - 8.8.8.8
          - 8.8.4.4
      access-points:
        "YourWiFiName":
          password: "<your-password>"
```

## Important notes:

- Replace `eth0` with your actual network interface name
- Adjust the IP address, subnet mask, and gateway to match your network
- The `/24` means a subnet mask of 255.255.255.0
- Make sure the static IP is outside your router's DHCP range to avoid conflicts
- Always test the configuration before rebooting to ensure you don't lose network access

If you encounter issues, you can revert by editing the file again and setting `dhcp4: true`, then running `sudo netplan apply`.
