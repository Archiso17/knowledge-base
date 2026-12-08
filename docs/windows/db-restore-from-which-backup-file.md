# Db Restore From Which Backup File

```sql
SELECT
    rh.restore_date,
    rh.destination_database_name,
    rh.restore_type,
    rh.user_name,
    bs.database_name AS backup_database,
    bs.server_name AS backup_server,
    bmf.physical_device_name AS backup_file
FROM msdb.dbo.restorehistory rh
JOIN msdb.dbo.backupset bs
    ON rh.backup_set_id = bs.backup_set_id
JOIN msdb.dbo.backupmediafamily bmf
    ON bs.media_set_id = bmf.media_set_id
WHERE rh.destination_database_name = 'db-name'
ORDER BY rh.restore_date DESC;
```
