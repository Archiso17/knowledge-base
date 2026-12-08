# Postgres

To back up and restore a PostgreSQL database, including stored procedures, using both CLI and GUI methods, follow these steps:

---

### **CLI Method (Using `pg_dump` and `psql`)**

#### **1. Full Backup**
- **Command**:
  ```bash
  pg_dump -U <username> -d <database_name> -f <backup_file.sql>
  ```
  - Replace `<username>`, `<database_name>`, and `<backup_file.sql>` with your PostgreSQL username, database name, and desired backup filename.
  - **Flags**:
    - `-U`: PostgreSQL username.
    - `-d`: Database name.
    - `-f`: Output file.
  - **Stored Procedures**: Automatically included as part of the schema.

- **Example**:
  ```bash
  pg_dump -U postgres -d mydb -f mydb_backup.sql
  ```

#### **2. Restore**
- **Command**:
  ```bash
  psql -U <username> -d <database_name> -f <backup_file.sql>
  ```
  - Ensure the target database exists. If not, create it first:
    ```bash
    createdb -U <username> <database_name>
    ```
  - **Example**:
    ```bash
    psql -U postgres -d mydb -f mydb_backup.sql
    ```

---

### **GUI Method (Using pgAdmin)**

#### **1. Full Backup**
1. Open **pgAdmin** and connect to your server.
2. Right-click the target database > **Backup**.
3. Configure options:
   - **Filename**: Set the backup file path (e.g., `mydb_backup.sql`).
   - **Format**: Choose `Plain` or `Custom` (plain generates a SQL script).
   - **Dump Options**:
     - Enable **Schema** and **Data** (ensure stored procedures are included).
     - Disable "Only schema" and "Only data" for a full backup.
4. Click **Backup** to start.

#### **2. Restore**
1. Right-click the target database or server > **Restore**.
2. Configure options:
   - **Filename**: Select the backup file (e.g., `mydb_backup.sql`).
   - **Restore Options**:
     - Enable **Clean before restore** to drop existing objects.
     - Ensure **Schema** and **Data** are selected.
3. Click **Restore** to execute.

---

### **Key Notes**
- **Stored Procedures**: Included automatically in schema dumps. No extra steps needed.
- **Permissions**: Ensure the user has `SELECT` (for backup) and `CREATE` (for restore) privileges.
- **Large Databases**: Use `-Fc` (custom format) with `pg_dump` and `pg_restore -j <threads>` for faster backups/restores.
- **Security**: Backup files contain sensitive data. Store them securely.

---

By following these steps, you can fully back up and restore PostgreSQL databases, including stored procedures, using CLI or GUI tools.
