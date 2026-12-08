# Oracle DB Troubleshoot

telnet <IP> <1521>

lsnrctl status

sqlplus / as sysdba

select instance_name, status from v$instance;

if not started then;
startup;
