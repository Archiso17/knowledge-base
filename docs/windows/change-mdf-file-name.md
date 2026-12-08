
You **can change the physical MDF filename** of a production SQL Server database, but you must do it **safely** with the correct steps.  
Below is the proper method.

---
# Change Mdf File Name

### ⚠️ You must have **sysadmin** privileges on SQL Server.

---

# **Step-by-Step**

## **1. Check current file name**

```sql
USE db_test1;
EXEC sp_helpfile;
```

You will see something like:

|file_name|physical_name|
|---|---|
|db_test1|D:\SQLData\db_test101.mdf|
|db_test1_log|D:\SQLLogs\db_test1_log.ldf|

---

## **2. Set the database to single-user mode**

```sql
ALTER DATABASE db_test1 SET SINGLE_USER WITH ROLLBACK IMMEDIATE;
```

---

## **3. Detach the database**

```sql
EXEC sp_detach_db 'db_test1';
```

---

## **4. Rename the MDF file in Windows**

Go to the database storage path:

```
D:\SQLData\
```

Rename:

```
db_test101.mdf → db_test1.mdf
```

Make sure you **do NOT rename the LDF** unless required.

---

## **5. Re-attach database with the new MDF name**

```sql
CREATE DATABASE db_test1 
ON (FILENAME = 'D:\SQLData\db_test1.mdf'),
   (FILENAME = 'D:\SQLLogs\db_test1_log.ldf')
FOR ATTACH;
```

---

## **6. Return to multi-user mode**

```sql
ALTER DATABASE db_test1 SET MULTI_USER;
```

---

# ✅ Done

Your MDF file now matches your database name.

---

# 🔎 **Important Notes**

- This process **does not change database name** (only file name).
    
- If your LDF file also has a wrong name, you can rename it using the same method.
    
- Always take a backup before doing this on production.
    

---

If you want, I can provide you a **safe script to automate the rename** or check your environment before running.
