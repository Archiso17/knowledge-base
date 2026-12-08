# Backup Script For Mysql Db With Sp

```bash
#!/bin/bash

BACKUPDIR="/root/dbbackup"
DATE=`date "+%Y-%m-%d_%I:%M"`

	#retention period for backup clean which is older than 14days
#retention command
find $BACKUPDIR -type f -name "*.sql.gz" -mtime +14 -exec rm {} \;

#backup command using mysqldump
mysqldump --login-path=mysqlcred --routines analytics | gzip -9 > ${BACKUPDIR}/FULL_COMPRESS_BACKUP-${DATE}.sql.gz

```
