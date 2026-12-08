# Transparent Data Encryption (TDE) in Microsoft SQL Server

> **Reference Video:** [Transparent Data Encryption in SQL Server | TDE in SQL Server | Encryption in SQL | Ms SQL](https://youtu.be/hUSAv81yfQ0)

---

## Table of Contents

1. [Overview](#1-overview)
2. [How TDE Works](#2-how-tde-works)
3. [Encryption Key Hierarchy](#3-encryption-key-hierarchy)
4. [Supported Platforms & Editions](#4-supported-platforms--editions)
5. [Limitations & Considerations](#5-limitations--considerations)
6. [Implementing TDE — Step-by-Step](#6-implementing-tde--step-by-step)
7. [Backing Up the Certificate & Private Key](#7-backing-up-the-certificate--private-key)
8. [Restoring a TDE-Encrypted Database to Another Server](#8-restoring-a-tde-encrypted-database-to-another-server)
9. [Monitoring TDE Status](#9-monitoring-tde-status)
10. [Disabling TDE](#10-disabling-tde)
11. [TDE Scan — Suspend & Resume (SQL Server 2019+)](#11-tde-scan--suspend--resume-sql-server-2019)
12. [TDE vs Other Encryption Methods](#12-tde-vs-other-encryption-methods)
13. [Best Practices](#13-best-practices)

---

## 1. Overview

**Transparent Data Encryption (TDE)** is a SQL Server security feature introduced in **SQL Server 2008** that encrypts the physical database files — both data files (`.mdf`, `.ndf`) and transaction log files (`.ldf`) — at rest.

The word *transparent* means the encryption and decryption process is completely invisible to applications that access the database. No changes to application code or connection strings are required.

### What TDE Protects

| Scope | Protected? |
|-------|-----------|
| Data files (`.mdf`, `.ndf`) | ✅ Yes |
| Transaction log files (`.ldf`) | ✅ Yes |
| Database backups (`.bak`) | ✅ Yes (automatically) |
| `tempdb` | ✅ Yes (automatically encrypted when any user DB uses TDE) |
| Data in memory (buffer pool) | ❌ No |
| Data in transit (network) | ❌ No |
| Column-level/row-level data | ❌ No |

### Why Use TDE?

- Protects against **physical theft** of drives, backup tapes, or disk media
- Enables compliance with regulations such as **GDPR**, **HIPAA**, **PCI-DSS**, and other data-at-rest requirements
- No application changes needed — fully transparent to users and applications
- Works with **AES** (Advanced Encryption Standard) and **3DES** (Triple DES) encryption algorithms

---

## 2. How TDE Works

TDE performs **real-time I/O encryption and decryption** at the page level:

```
Disk (Encrypted Pages)
        ↕  encrypted/decrypted on I/O
SQL Server Buffer Pool (Plaintext Pages in Memory)
```

1. When a page is **read from disk** → it is decrypted into memory
2. When a page is **written to disk** → it is encrypted before being written
3. This happens at every I/O operation — users and applications always see plaintext data in memory

> **Note:** TDE does **not** increase the size of the encrypted database files.

---

## 3. Encryption Key Hierarchy

TDE uses a layered key hierarchy to secure the Database Encryption Key (DEK). Understanding this hierarchy is critical for recovery and migration.

```
Windows DPAPI (Data Protection API)
        │
        ▼
Service Master Key (SMK)          ← Auto-created by SQL Server; stored in master DB
        │
        ▼
Database Master Key (DMK)         ← Created in master DB; protected by SMK + password
        │
        ▼
TDE Certificate                   ← Created in master DB; protected by the DMK
        │
        ▼
Database Encryption Key (DEK)     ← Created in the USER database; protected by the certificate
        │
        ▼
Encrypted Database Files (.mdf / .ldf / .bak)
```

| Key / Object | Location | Description |
|---|---|---|
| **DPAPI** | Windows OS | Root of the hierarchy; protects the SMK |
| **SMK** (Service Master Key) | `master` DB | Auto-created on first SQL Server start |
| **DMK** (Database Master Key) | `master` DB | Symmetric key; protects certificates |
| **Certificate** | `master` DB | Protects the DEK; **must be backed up separately** |
| **DEK** (Database Encryption Key) | User DB | Symmetric key that performs actual encryption |

> **Important:** The DEK is stored in the user database boot record and is used during recovery. It cannot be exported from the database directly.

---

## 4. Supported Platforms & Editions

| Platform | TDE Support |
|---|---|
| SQL Server 2008 – 2017 | Enterprise Edition only |
| SQL Server 2019+ | Enterprise, Standard, and Web editions |
| Azure SQL Database | Enabled by default (service-managed) |
| Azure SQL Managed Instance | Enabled at instance level by default |
| Azure Synapse Analytics | Must be manually enabled |

> SQL Server 2019 extended TDE availability to **Standard** and **Web** editions without limitations.

---

## 5. Limitations & Considerations

- ❌ TDE **cannot** be used on system databases (`master`, `model`, `msdb`)
- ❌ `tempdb` **cannot** be encrypted directly — it is automatically encrypted when any user database uses TDE
- ❌ TDE does **not** encrypt data in memory or data transmitted over network connections
- ❌ TDE does **not** provide column-level or row-level encryption (use **Always Encrypted** for that)
- ❌ If a filegroup is marked `READ_ONLY`, enabling TDE on that database will **fail**
- ❌ Moving a TDE-encrypted database to another server **requires** the certificate and private key backup
- ⚠️ Even after disabling TDE, keep the certificate — parts of the transaction log may still be protected until a full backup is completed
- ⚠️ An expired certificate **can still** be used to encrypt/decrypt with TDE — expiry only affects new certificate issuance

---

## 6. Implementing TDE — Step-by-Step

All steps must be performed with appropriate `sysadmin` or `CONTROL SERVER` privileges.

### Step 1 — Create the Database Master Key (DMK) in `master`

```sql
USE master;
GO

CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<your-password>';
GO
```

> Use a **very strong password** and store it securely. You will need it to restore the DMK if SQL Server cannot auto-decrypt it.

### Step 2 — Create a Certificate Protected by the DMK

```sql
USE master;
GO

CREATE CERTIFICATE TDE_Cert
    WITH SUBJECT = 'TDE Certificate for MyDatabase';
GO
```

> Some DBAs name the certificate after the database being encrypted (e.g., `TDE_MyDatabase_Cert`) for easy identification. The subject is informational only.

### Step 3 — Create the Database Encryption Key (DEK) in the Target Database

```sql
USE MyDatabase;
GO

CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER CERTIFICATE TDE_Cert;
GO
```

**Supported algorithms:**

| Algorithm | Key Size | Notes |
|---|---|---|
| `AES_128` | 128-bit | AES; good performance |
| `AES_192` | 192-bit | AES |
| `AES_256` | 256-bit | AES; **recommended** |
| `TRIPLE_DES_3KEY` | 168-bit | Legacy; use AES instead |

### Step 4 — Enable Encryption on the Database

```sql
USE master;
GO

ALTER DATABASE MyDatabase
    SET ENCRYPTION ON;
GO
```

> After this command, SQL Server starts an **encryption scan** — it reads every page in the database and re-writes it encrypted. This may take time on large databases.

---

## 7. Backing Up the Certificate & Private Key

> ⚠️ **Critical:** Back up the certificate immediately after creation. Without it, you **cannot** restore or attach a TDE-encrypted database on any other server.

```sql
USE master;
GO

BACKUP CERTIFICATE TDE_Cert
    TO FILE = 'C:\SecureBackup\TDE_Cert.cer'
    WITH PRIVATE KEY (
        FILE = 'C:\SecureBackup\TDE_CertKey.pvk',
        ENCRYPTION BY PASSWORD = '<your-password>'
    );
GO
```

**Best practices for certificate backup storage:**

- Store in a **separate physical location** from the SQL Server
- Keep in an encrypted vault or secure file storage
- Document the password in your organization's password management system (e.g., KeePass, CyberArk)
- Retain even after TDE is disabled on a database

---

## 8. Restoring a TDE-Encrypted Database to Another Server

When moving or restoring an encrypted database to a different SQL Server instance, follow these steps on the **target server**.

### Step 1 — Create the Master Key on the Target Server

```sql
USE master;
GO

CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<your-password>';
GO
```

### Step 2 — Copy Certificate Files to the Target Server

Copy `TDE_Cert.cer` and `TDE_CertKey.pvk` from the backup location to a secure path on the target server (e.g., `C:\SecureBackup\`).

### Step 3 — Restore the Certificate on the Target Server

```sql
USE master;
GO

CREATE CERTIFICATE TDE_Cert
    FROM FILE = 'C:\SecureBackup\TDE_Cert.cer'
    WITH PRIVATE KEY (
        FILE = 'C:\SecureBackup\TDE_CertKey.pvk',
        DECRYPTION BY PASSWORD = '<your-password>'
    );
GO
```

### Step 4 — Restore the Encrypted Database

```sql
RESTORE DATABASE MyDatabase
    FROM DISK = 'C:\Backups\MyDatabase.bak'
    WITH MOVE 'MyDatabase' TO 'D:\Data\MyDatabase.mdf',
         MOVE 'MyDatabase_log' TO 'D:\Logs\MyDatabase_log.ldf',
         RECOVERY;
GO
```

> The restored database will inherit the encryption state from the backup. No `ALTER DATABASE SET ENCRYPTION ON` is needed.

---

## 9. Monitoring TDE Status

### Check Encryption State of All Databases

```sql
SELECT
    d.name                          AS DatabaseName,
    d.is_encrypted                  AS IsEncrypted,
    dek.encryption_state            AS EncryptionState,
    dek.percent_complete            AS PercentComplete,
    dek.key_algorithm               AS Algorithm,
    dek.key_length                  AS KeyLength,
    dek.encryptor_type              AS EncryptorType
FROM sys.databases AS d
INNER JOIN sys.dm_database_encryption_keys AS dek
    ON d.database_id = dek.database_id
ORDER BY d.name;
GO
```

### Encryption State Values

| State | Meaning |
|---|---|
| `0` | No DEK present; not encrypted |
| `1` | Unencrypted |
| `2` | Encryption in progress |
| `3` | Encrypted |
| `4` | Key change in progress |
| `5` | Decryption in progress |

### Check Certificates in Master

```sql
USE master;
GO

SELECT
    name,
    subject,
    expiry_date,
    pvt_key_encryption_type_desc
FROM sys.certificates
WHERE name LIKE 'TDE%';
GO
```

### Check Database Master Keys

```sql
USE master;
GO

SELECT
    name,
    symmetric_key_id,
    key_algorithm,
    key_length,
    create_date,
    modify_date
FROM sys.symmetric_keys
WHERE name = '##MS_DatabaseMasterKey##';
GO
```

---

## 10. Disabling TDE

To remove encryption from a database:

```sql
-- Step 1: Turn off encryption
ALTER DATABASE MyDatabase
    SET ENCRYPTION OFF;
GO

-- Step 2: Drop the DEK (only after encryption_state = 1)
USE MyDatabase;
GO

DROP DATABASE ENCRYPTION KEY;
GO
```

> After setting encryption OFF, SQL Server runs a **decryption scan** — wait until `encryption_state` returns to `1` (Unencrypted) before dropping the DEK.

> ⚠️ Even after disabling TDE, **retain the certificate** until a full database backup is taken, as the transaction log may still contain encrypted data references.

```sql
--CHECK the encryption status on instances

SELECT DB_NAME(database_id) AS DatabaseName, encryption_state,
encryption_state_desc =
CASE encryption_state
         WHEN '0'  THEN  'No database encryption key present, no encryption'
         WHEN '1'  THEN  'Unencrypted'
         WHEN '2'  THEN  'Encryption in progress'
         WHEN '3'  THEN  'Encrypted'
         WHEN '4'  THEN  'Key change in progress'
         WHEN '5'  THEN  'Decryption in progress'
         WHEN '6'  THEN  'Protection change in progress (The certificate or asymmetric key that is encrypting the database encryption key is being changed.)'
         ELSE 'No Status'
         END,
percent_complete,encryptor_thumbprint, encryptor_type  FROM sys.dm_database_encryption_keys
```

---

## 11. TDE Scan — Suspend & Resume (SQL Server 2019+)

SQL Server 2019 introduced the ability to **pause and resume** the TDE encryption/decryption scan. This is useful to avoid performance impact during peak hours.

### Suspend the Encryption Scan

```sql
ALTER DATABASE MyDatabase
    SET ENCRYPTION SUSPEND;
GO
```

### Resume the Encryption Scan

```sql
ALTER DATABASE MyDatabase
    SET ENCRYPTION RESUME;
GO
```

### Check Scan Progress

```sql
SELECT
    db_name(database_id)    AS DatabaseName,
    encryption_state,
    percent_complete,
    encryption_state_desc
FROM sys.dm_database_encryption_keys;
GO
```

---

## 12. TDE vs Other Encryption Methods

| Feature | TDE | Always Encrypted | Column-Level Encryption |
|---|---|---|---|
| **Scope** | Entire database files | Selected columns | Selected columns |
| **Encryption at rest** | ✅ | ✅ | ✅ |
| **Encryption in transit** | ❌ | ✅ | ❌ |
| **Transparent to app** | ✅ | Partial | ❌ |
| **Granularity** | File/page level | Column level | Column level |
| **Performance overhead** | Low (~3–5%) | Moderate | Moderate |
| **Use case** | Protect physical files & backups | Protect specific sensitive columns from DBAs | Protect specific columns |
| **Key management** | SQL Server certificates | Client-side keys (never exposed to server) | SQL Server symmetric keys |

---

## 13. Best Practices

1. **Back up the certificate immediately** after creating it and store it off-server in a secure location.

2. **Use AES_256** as the encryption algorithm for maximum security.

3. **Use strong passwords** for both the Database Master Key and the certificate private key backup.

4. **Name certificates meaningfully** (e.g., `TDE_ProdDB_2024`) to make key management easier.

5. **Document everything** — record the certificate name, creation date, backup location, and responsible DBA.

6. **Do not delete the certificate** even after disabling TDE — retain until a full, clean backup is available.

7. **Test the restore process** — periodically verify that you can successfully restore an encrypted database on a test server using the backed-up certificate.

8. **Use TDE Scan Suspend/Resume** (SQL Server 2019+) during initial encryption of large databases to minimize production impact.

9. **Monitor encryption state** regularly using `sys.dm_database_encryption_keys`.

10. **Combine with other security layers** — TDE is one layer. Also implement access controls, audit logging, network encryption (SSL/TLS), and Always Encrypted for sensitive column data.

11. **For Azure SQL**, prefer **Customer-Managed Keys (CMK)** via Azure Key Vault for higher control over the TDE protector, rather than the default service-managed keys.

---

## Quick Reference — All T-SQL Commands

```sql
-- == SETUP ==

-- Create DMK in master
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<your-password>';

-- Create TDE certificate
CREATE CERTIFICATE TDE_Cert WITH SUBJECT = 'TDE Certificate';

-- Create DEK in user database
USE MyDatabase;
CREATE DATABASE ENCRYPTION KEY
    WITH ALGORITHM = AES_256
    ENCRYPTION BY SERVER CERTIFICATE TDE_Cert;

-- Enable TDE
ALTER DATABASE MyDatabase SET ENCRYPTION ON;

-- == BACKUP ==

BACKUP CERTIFICATE TDE_Cert
    TO FILE = 'C:\Backup\TDE_Cert.cer'
    WITH PRIVATE KEY (
        FILE = 'C:\Backup\TDE_CertKey.pvk',
        ENCRYPTION BY PASSWORD = '<your-password>'
    );

-- == RESTORE ON TARGET SERVER ==

USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<your-password>';

CREATE CERTIFICATE TDE_Cert
    FROM FILE = 'C:\Backup\TDE_Cert.cer'
    WITH PRIVATE KEY (
        FILE = 'C:\Backup\TDE_CertKey.pvk',
        DECRYPTION BY PASSWORD = '<your-password>'
    );

RESTORE DATABASE MyDatabase FROM DISK = 'C:\Backup\MyDatabase.bak' WITH RECOVERY;

-- == MONITORING ==

SELECT d.name, d.is_encrypted, dek.encryption_state, dek.percent_complete,
       dek.key_algorithm, dek.key_length
FROM sys.databases d
INNER JOIN sys.dm_database_encryption_keys dek ON d.database_id = dek.database_id;

-- == DISABLE TDE ==

ALTER DATABASE MyDatabase SET ENCRYPTION OFF;
-- Wait for encryption_state = 1, then:
USE MyDatabase;
DROP DATABASE ENCRYPTION KEY;

-- == SQL SERVER 2019+ SCAN CONTROL ==

ALTER DATABASE MyDatabase SET ENCRYPTION SUSPEND;
ALTER DATABASE MyDatabase SET ENCRYPTION RESUME;
```

---

## References

- [Microsoft Learn — Transparent Data Encryption (TDE)](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption)
- [Microsoft Learn — TDE for Azure SQL](https://learn.microsoft.com/en-us/azure/azure-sql/database/transparent-data-encryption-tde-overview)
- [SQL Server Tutorial — TDE](https://www.sqlservertutorial.net/sql-server-administration/sql-server-tde/)
- [SQLShack — Configuring TDE in SQL Server](https://www.sqlshack.com/how-to-configure-transparent-data-encryption-tde-in-sql-server/)
- [Red Gate Simple Talk — TDE Encryption Hierarchy](https://www.red-gate.com/simple-talk/databases/sql-server/t-sql-programming-sql-server/encrypting-sql-server-transparent-data-encryption-tde/)
- https://www.sqlshack.com/restoring-transparent-data-encryption-tde-enabled-databases-on-a-different-server/
- 

---

*Document prepared based on the YouTube video: [TDE in SQL Server](https://youtu.be/hUSAv81yfQ0)*

----

How to Check if a SQL Server Backup File is TDE Encrypted

Quick Reference Guide

---
Method 1: T-SQL - RESTORE HEADERONLY (Recommended)

Run this command against your .bak file:

RESTORE HEADERONLY
FROM DISK = 'C:\Path\To\YourBackup.bak';

Key Columns to Check in Output:

┌─────────────────────┬───────────────────────────────────┬─────────────────────┐
│       Column        │        TDE Encrypted Value        │ Non-Encrypted Value │
├─────────────────────┼───────────────────────────────────┼─────────────────────┤
│ Algorithm           │ AES_256, AES_128, TRIPLE_DES_3KEY │ NULL                │
├─────────────────────┼───────────────────────────────────┼─────────────────────┤
│ EncryptorThumbprint │ Non-NULL (e.g., 0xABC123...)      │ NULL                │
├─────────────────────┼───────────────────────────────────┼─────────────────────┤
│ EncryptionAlgorithm │ AES_256 / AES_128 / etc.          │ NULL                │
└─────────────────────┴───────────────────────────────────┴─────────────────────┘

---
Method 2: T-SQL - RESTORE FILELISTONLY

RESTORE FILELISTONLY
FROM DISK = 'C:\Path\To\YourBackup.bak';

Check the IsEncrypted column:

▎ 1 = TDE Encrypted  |  0 = Not Encrypted

---
Method 3: dbatools (PowerShell)

Prerequisites

Install-Module dbatools  # Run as Admin

Full Output

$backup = Read-DbaBackupHeader -Path 'C:\Path\To\YourBackup.bak'
$backup | Select-Object DatabaseName, BackupSize, CompressedBackupSize,
    @{N='IsEncrypted';E={$_.Algorithm -ne $null}}, Algorithm, EncryptorThumbprint

True/False Only

(Read-DbaBackupHeader -Path 'C:\Path\To\YourBackup.bak').Algorithm -ne $null

Using Backup History (if on same server)

Get-DbaDbBackupHistory -SqlInstance 'YourServer' -Database 'YourDB' -Last 1

---
Quick Decision Matrix

┌───────────────────────────────┬──────────────────────────────────────┬───────────────────────────────┐
│            Method             │               Best For               │ Shows Certificate Thumbprint? │
├───────────────────────────────┼──────────────────────────────────────┼───────────────────────────────┤
│ RESTORE HEADERONLY            │ Native, no tools needed, most detail │ ✅ Yes                        │
├───────────────────────────────┼──────────────────────────────────────┼───────────────────────────────┤
│ RESTORE FILELISTONLY          │ Quick yes/no check                   │ ❌ No                         │
├───────────────────────────────┼──────────────────────────────────────┼───────────────────────────────┤
│ dbatools Read-DbaBackupHeader │ Automation, scripts, CI/CD pipelines │ ✅ Yes                        │
└───────────────────────────────┴──────────────────────────────────────┴───────────────────────────────┘

---
⚠ Important Note

▎ Even if you disabled TDE on the live database, the backup file retains the encryption from when it was created. If the backup shows as encrypted, you MUST restore the certificate/private key on the target server before you can restore the database.

---
