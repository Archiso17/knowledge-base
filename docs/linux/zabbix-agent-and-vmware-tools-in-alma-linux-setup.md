
# vmware tools
dnf install open-vm-tools
systemctl status vmtoolsd
systemctl enable --now vmtoolsd

----------------

# zabbix agent

dnf install epel-release
rpm -Uvh https://repo.zabbix.com/zabbix/6.0/rhel/9/x86_64/zabbix-release-latest-6.0.el9.noarch.rpm

zabbix agent v:
wget [https://repo.zabbix.com/zabbix/6.4/rhel/9/x86_64/zabbix-agent-6.4.10-release1.el9.x86_64.rpm](https://repo.zabbix.com/zabbix/6.4/rhel/9/x86_64/zabbix-agent-6.4.10-release1.el9.x86_64.rpm "https://repo.zabbix.com/zabbix/6.4/rhel/9/x86_64/zabbix-agent-6.4.10-release1.el9.x86_64.rpm")

dnf clean all
dnf install zabbix-agent
systemctl enable --now zabbix-agent

vim /etc/zabbix_agentd.conf
![Pasted image 20250609122101](../assets/pasted-image-20250609122101.png)
![Pasted image 20250609122119](../assets/pasted-image-20250609122119.png)

systemctl restart zabbix-agent
firewall-cmd --add-port=10050/tcp --permanent
firewall-cmd --reload
lsof -i :10050
tail -f /var/log/zabbix/zabbix_agentd.log
