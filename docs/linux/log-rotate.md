# Log Rotate

cat logrotation.sh 
#!/bin/bash
echo $(logrotate -d /root/LogRotateNewFiles)
echo "This is before"
exit 1
echo "This is after"

cat LogRotateNewFiles 
/opt/wildfly/standalone/log/*.log
{
    daily
    rotate 14
    missingok
    dateext
    compress
    compresscmd /bin/gzip
    uncompresscmd /bin/gunzip
    compressext .gz
    copytruncate
}
