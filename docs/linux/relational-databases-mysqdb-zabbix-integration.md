# Troubleshoot of Mysqld high cpu utilization

mariadb
mysql - 
	mysql  Ver 8.0.36 for Linux on x86_64 (Source distribution) (prod)
	mysql  Ver 8.0.41 for Linux on x86_64 (Source distribution) (uat)

`template_db_mysql.conf`
```conf
UserParameter=mysql.ping[*], mysqladmin -h"$1" -P"$2" ping
UserParameter=mysql.get_status_variables[*], mysql -h"$1" -P"$2" -sNX -e "show global status"
UserParameter=mysql.version[*], mysqladmin -s -h"$1" -P"$2" version
UserParameter=mysql.db.discovery[*], mysql -h"$1" -P"$2" -sN -e "show databases"
UserParameter=mysql.dbsize[*], mysql -h"$1" -P"$2" -sN -e "SELECT COALESCE(SUM(DATA_LENGTH + INDEX_LENGTH),0) FROM INFORMATION_SCHEMA.TABLES WHERE TABLE_SCHEMA='$3'"
UserParameter=mysql.replication.discovery[*], mysql -h"$1" -P"$2" -sNX -e "show replica status" 2>/dev/null || mysql -h"$1" -P"$2" -sNX -e "show slave status"
UserParameter=mysql.slave_status[*], mysql -h"$1" -P"$2" -sNX -e "show $3 status"
```

https://git.zabbix.com/projects/ZBX/repos/zabbix/browse/templates/db/mysql_agent?at=refs%2Fheads%2Frelease%2F7.0

# Troubleshoot of Mysqld high cpu utilization

![Pasted image 20251125145924](../assets/pasted-image-20251125145924.png)

![Pasted image 20251125145957](../assets/pasted-image-20251125145957.png)
