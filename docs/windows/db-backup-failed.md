# DB Backup Failed

One or more recovery units belonging to database 'DB_test' failed to generate a checkpoint. This is typically caused by lack of system resources such as disk or memory, or in some cases due to database corruption. Examine previous entries in the error log for more detailed information on this failure. [SQLSTATE 42000] (Error 5901) BACKUP DATABASE is terminating abnormally. [SQLSTATE 42000] (Error 3013) Warning: Fatal error 9003 occurred at Feb 24 2025 11:00PM. Note the error and time, and contact your system administrator. [SQLSTATE HY000] (Error 21). The step failed.

To resolve the SQL Server backup failure caused by checkpoint issues and database errors, follow these steps:

### 1. **Check System Resources**
   - **Disk Space:**  
     Verify free space on all drives (database files, transaction logs, backup destination).  
     - Use `sp_helpfile` to locate database files.  
     - Free up space if disks are full (e.g., purge old backups/temp files).  

   - **Memory:**  
     Ensure SQL Server has sufficient memory. Check for memory pressure via:  
     ```sql
     SELECT [type], pages_kb FROM sys.dm_os_memory_clerks;
     ```

### 2. **Investigate Database Corruption**
   - **Run Integrity Checks:**  
     Execute `DBCC CHECKDB` to identify corruption:  
     ```sql
     DBCC CHECKDB ('DB_test') WITH NO_INFOMSGS, ALL_ERRORMSGS;
     ```
     - If corruption is found, attempt repairs:  
       ```sql
       ALTER DATABASE DB_test SET SINGLE_USER;
       DBCC CHECKDB ('DB_test', REPAIR_ALLOW_DATA_LOSS); -- Use cautiously
       ALTER DATABASE DB_test SET MULTI_USER;
       ```
     - **Restore from Backup** if repair risks data loss.

### 3. **Check Transaction Log Health**
   - **Log File Size/Status:**  
     Ensure the transaction log isn’t full or corrupted:  
     ```sql
     DBCC SQLPERF(LOGSPACE);
     ```
     - If the log is full, back it up or expand it:  
       ```sql
       BACKUP LOG DB_test TO DISK = '...'; -- If in FULL recovery mode
       ALTER DATABASE DB_test MODIFY FILE (NAME = 'LogFileName', SIZE = ...GB);
       ```

### 4. **Test Checkpoint Generation**
   - Manually trigger a checkpoint:  
     ```sql
     USE DB_test;
     CHECKPOINT;
     ```
     - If this fails, confirm resource availability or corruption.

### 5. **Review SQL Server Error Logs**
   - Look for entries around the failure time:  
     ```sql
     EXEC xp_readerrorlog 0, 1, N'DB_test', N'error'; -- Check recent logs
     ```
   - Address any logged issues (e.g., I/O errors, access denials).

### 6. **Adjust Backup Strategy**
   - **Use Alternative Backup Targets:**  
     Backup to a different drive with sufficient space.  
   - **Disable Compression:**  
     Reduce resource usage during backup:  
     ```sql
     BACKUP DATABASE DB_test TO DISK = '...' WITH COMPRESSION; -- Or NO_COMPRESSION
     ```

### 7. **Emergency Recovery (If Log Corruption is Confirmed)**
   - Force the database online if recovery fails:  
     ```sql
     ALTER DATABASE DB_test SET EMERGENCY;
     ALTER DATABASE DB_test SET SINGLE_USER;
     DBCC CHECKDB ('DB_test', REPAIR_ALLOW_DATA_LOSS);
     ALTER DATABASE DB_test SET MULTI_USER;
     ```

### 8. **Preventive Measures**
   - **Schedule Regular Integrity Checks:**  
     Use Jobs to run `DBCC CHECKDB` weekly.  
   - **Monitor Disk/Memory:**  
     Set alerts for low resources.  
   - **Validate Backups:**  
     Periodically restore backups to ensure they’re usable.

### Example Commands:
```sql
-- Check database file locations
USE DB_test;
EXEC sp_helpfile;

-- Free space check (via SSMS or OS)
EXEC xp_fixeddrives;

-- Example backup with compression disabled
BACKUP DATABASE DB_test TO DISK = 'D:\Backups\DB_test.bak' WITH INIT, NO_COMPRESSION;
```

**Next Steps:**  
- If corruption persists, restore from the last known good backup.  
- Contact Microsoft Support if the root cause is unclear or critical data is at risk.  

**Note:** Always test repairs in a non-production environment first.
