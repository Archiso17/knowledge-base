# MYSQL Binlog Retention

```bash
/etc/my.cnf.d/

cat mysql-server.cnf
log_bin=/var/lib/mysql/binlog
max_binlog_size=1024M
binlog_expires_logs_seconds=604800

```

```mysql
SHOW GLOBAL VARIABLES LIKE 'max_binlog_size';
SHOW GLOBAL VARIABLES LIKE 'binlog_expire_logs_seconds';
SHOW VARIABLES LIKE 'max_binlog_size%';
SHOW VARIABLES LIKE 'binlog%';
SHOW VARIABLES LIKE 'log_bin%';
mysqladmin --login-path=mysqlcred variables

 SET GLOBAL max_binlog_size = 1073741824;
 SET GLOBAL binlog_expire_logs_seconds = 604800;

```
