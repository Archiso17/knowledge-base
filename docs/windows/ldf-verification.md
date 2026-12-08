# LDF Verification

SELECT name, log_reuse_wait_desc, recovery_model_desc FROM sys.databases

FULL recovery → log only truncated after a LOG BACKUP

The log_reuse_wait_desc column tells you why the log can't be reused yet:

|   |   |
|---|---|
|Value|Meaning|
|NOTHING|Log can be reused freely|
|LOG_BACKUP|Waiting for a log backup (FULL recovery)|
|ACTIVE_TRANSACTION|Long-running open transaction|
|REPLICATION|Log reader hasn't consumed it yet|
|DATABASE_MIRRORING / HADR|Not yet sent to mirror/secondary|

🛠️ How to Control Log Growth

1. Take regular log backups (FULL recovery model)

sql

   BACKUP LOG YourDB TO DISK = 'D:\Backups\YourDB_log.bak'

1. Shrink the log after freeing space (use sparingly)

sql

   DBCC SHRINKFILE (YourDB_log, 1);

1. Set a sensible auto-growth value (avoid % growth — use fixed MB instead)

sql

   ALTER DATABASE YourDB   MODIFY FILE (NAME = YourDB_log, FILEGROWTH = 512MB);

1. Switch to SIMPLE recovery if you don't need point-in-time restore

sql

   ALTER DATABASE YourDB SET RECOVERY SIMPLE;
