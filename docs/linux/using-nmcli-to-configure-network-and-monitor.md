# Using Nmcli To Configure Network And Monitor

nmcli device
dnf install -y nmstate

![Pasted image 20250414192943](../assets/pasted-image-20250414192943.png)

nmcli con add con-name ethernet1 ifname enp7s0 type ethernet

nmstatectl show enp7s0

### modify the connection to static
nmcli con modify ethernet1 ipv4.addresses 192.168.122.110

Note
Modifying the ipv4 address field without specifying a subnet mask (also called a prefix) will default to `/32`, or only a single IP address. If you wish to add a different subnet mask, for example `/24`, append it to the IP address in the `nmcli con modify` command.

### configure the gateway
nmcli con modify ethernet1 ipv4.gateway 192.168.122.1

### configure the static connection in one command

nmcli con modify ethernet1 ipv4.addresses 192.168.122.110 ipv4.gateway 192.168.122.1 ipv4.method manual

### activating the  connection
nmcli con up ethernet1
nmstatectl show enp7s0 | grep -A 10 ipv4
nmstatectl show | grep -A 10 routes

## configure the DNS

nmcli con modify ethernet1 ipv4.dns 172.17.0.254
nmcli con up ethernet1
grep 'nameserver' /etc/resolv.conf
