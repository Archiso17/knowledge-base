# Always On Availability Groups And DR On MSSQL

**Always‑On High‑Availability (HA) + Disaster‑Recovery (DR) for Microsoft SQL Server – End‑to‑End Guide**

Below is a “single‑source‑of‑truth” checklist you can follow from the first planning decision to day‑2 operations. Every step is backed by the official Microsoft documentation (or a trusted tutorial) so you can copy‑paste the exact commands when you are ready.

---

## 1. Planning & Architecture

|Decision|What you need to decide|Why it matters|References|
|---|---|---|---|
|**SQL Server edition**|Enterprise (or Standard for basic AG). Only Enterprise supports **multiple synchronous replicas** and **automatic fail‑over**.|Determines number of replicas, read‑scale, and DR options.|Microsoft Docs – “Features supported by the editions of SQL Server”|
|**Number of nodes**|Minimum 2 for HA, + 1 (or more) in a remote site for DR. Each node can host **one** replica of a given AG.|Guarantees quorum and avoids a “split‑brain”.|WSFC node requirement – each node can host one replica20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|
|**Sync vs Async**|_Synchronous‑commit_ for the primary‑site replicas (zero data loss). _Asynchronous‑commit_ for the DR replica (allows latency).|Sync gives automatic fail‑over; Async is used when the remote site is reachable only over a WAN.|SQL Server AG concepts|
|**Quorum model**|Choose **Node‑and‑File share** (2‑node) or **Node‑and‑Disk** (≥3 nodes) or **Cloud Witness** if you are in Azure.|Determines how the cluster stays up when a site loses connectivity.|WSFC design guide|
|**Network topology**|• Dedicated private NIC for data replication (≥10 Gbps recommended).  <br>• Separate NIC for the AG Listener/client traffic.|Reduces latency and isolates HA traffic from other workloads.|Recommendations – dedicated adapters20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|
|**Backup placement**|Decide **Backup Preference** (Prefer Secondary, Secondary Only, Primary, Any). For DR you usually set **Prefer Secondary** so backups run on the remote replica and never hit the primary.|Keeps primary I/O free and gives a copy of the data in the DR site.|Backup preferences description24(https://www.sqlshack.com/configuring-a-sql-server-alwayson-high-availability-group/ "www.sqlshack.com")|
|**Read‑only routing**|Optional – define a listener‑side routing list that sends read‑only workloads to secondary replicas.|Allows you to off‑load reporting to the DR site.|AG read‑only routing docs|
|**DNS & IP**|Reserve a **static IP** (or a multi‑subnet set) for the AG listener and register a DNS name that is unique in the domain.|Clients connect to the listener name; the cluster moves the IP during fail‑over.|Listener prerequisites16(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/create-or-configure-an-availability-group-listener-sql-server?view=sql-server-ver17 "learn.microsoft.com")|

---

## 2. Prerequisite Checklist (must be true before you start)

|Item|How to verify / configure|Source|
|---|---|---|
|**Domain membership** – all servers must be members of the same AD domain and **not** a domain controller.|`System → Change… → Member of`|20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|
|**Supported Windows Server** – Server 2016 or newer (same version on all nodes).|`winver` or OS inventory.|20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|
|**Windows Server Failover Cluster (WSFC) feature installed** on each node.|`Add‑Roles‑Features → Failover Clustering`.|General WSFC docs|
|**WSFC validated** – run the **Validate a Configuration wizard** and fix any warnings.|Open **Failover Cluster Manager → Validate Cluster**.|WSFC best practice|
|**Quorum configuration** – plan witnesses, shared disks, or cloud witness.|`Get-ClusterQuorum`.|WSFC guide|
|**Service accounts** – create a domain account (e.g., **SQLAGSvc**) that has:  <br>• Local Administrator on each node  <br>• “Create Computer Objects” permission in the OU where the cluster objects will be created (or pre‑stage the computer objects).|AD Users & Computers → New User → Delegation.|SQL Server High‑Availability docs|
|**Network ports open** – TCP 1433 (SQL), TCP 5022 (default endpoint), and any static listener IPs.|Firewall rule: `New‑NetFirewallRule –DisplayName "SQL‑AG" –Direction Inbound –Protocol TCP –LocalPort 1433,5022`.|General firewall guidance|
|**Disk layout** – identical drive letters/paths on every replica (e.g., `D:\MSSQL\DATA`).|Plan and pre‑create drives before installing SQL.|Disk‑layout recommendation20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|
|**Sufficient storage** – enough space for primary + secondary copies of every database.|`SELECT size FROM sys.master_files`.|Storage guidelines20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")|

---

## 3. Build the Windows Server Failover Cluster

1. **Install WSFC feature** on each node.
2. **Validate the cluster** (`Validate a Configuration`).
3. **Create the cluster** – give it a meaningful name (e.g., `SQLAGCluster`).
    
    powershell
    
    ```powershell
    New-Cluster -Name SQLAGCluster -Node SQL01,SQL02 -StaticAddress 10.0.0.10
    ```
    
4. **Configure quorum** (cloud‑witness example):
    
    powershell
    
    ```powershell
    Set-ClusterQuorum -CloudWitness -AccountName "<AzureADAppID>" -AccessKey "<Key>"
    ```
    
5. **Add any additional nodes** (e.g., a DR node in a second site).

> After the cluster is up, you can see it in **Failover Cluster Manager** → **Roles** (empty for now).

---

## 4. Install & Patch SQL Server

- Perform a **clean install** of the same SQL version (e.g., SQL Server 2022) on every node.
- Choose **Mixed Mode authentication** and **add the service account** as the SQL Server service login.
- Apply the latest cumulative update (CU) and any required .NET hot‑fixes for AG (see “.NET hotfixes that support availability groups” in the prerequisites article).

---

## 5. Enable the “Always On Availability Groups” Feature

You can use SQL Server Configuration Manager **or** PowerShell.

**Configuration Manager steps** (illustrated in the docs):

1. Open **SQL Server Configuration Manager** → **SQL Server Services**.
2. Right‑click the instance → **Properties** → **Always On High Availability** tab.
3. Verify the **Windows failover cluster name** field shows your WSFC name.
4. Check **Enable Always On Availability Groups** → **OK**.
5. **Restart** the SQL service (or wait for the scheduled restart).

The property _IsHadrEnabled_ will now be **1**21(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/enable-and-disable-always-on-availability-groups-sql-server?view=sql-server-ver17 "learn.microsoft.com").

**PowerShell alternative** (useful for automation):

powershell

```powershell
Enable-SqlAlwaysOn -Path SQLSERVER:\SQL\SQL01\DEFAULT
```

(You must run PowerShell as Administrator.)21(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/enable-and-disable-always-on-availability-groups-sql-server?view=sql-server-ver17 "learn.microsoft.com")

---

## 6. Create the Database Mirroring Endpoints (once per instance)

sql

```sql
-- Run on each SQL instance
CREATE ENDPOINT HadrEndpoint
    AS TCP (LISTENER_PORT = 5022)
    FOR DATABASE_MIRRORING (ROLE = ALL);
GO
ALTER ENDPOINT HadrEndpoint STATE = STARTED;
GO
```

The endpoint name and port must match on all replicas.

---

## 7. Prepare the Databases

1. **Take a full backup** of each user database on the primary replica.
2. **Copy the backup** to each secondary node (shared folder, SMB, etc.).
3. **Restore with NORECOVERY** on every secondary:

sql

```sql
RESTORE DATABASE MyDB FROM DISK = '\\share\MyDB_full.bak'
    WITH NORECOVERY, MOVE 'MyDB_Data' TO 'D:\MSSQL\DATA\MyDB.mdf',
         MOVE 'MyDB_Log'  TO 'D:\MSSQL\LOG\MyDB.ldf';
GO
```

The restore leaves the database in **restoring** state, ready to join the AG.

---

## 8. Create the Availability Group

You can use SSMS wizard or T‑SQL. Below is a concise T‑SQL script that captures the most common options (sync‑commit primary, async‑commit DR, backup preference, read‑only routing).

sql

```sql
-- Run on the instance that will be the primary replica
CREATE AVAILABILITY GROUP [AG_HA_DR]
    WITH 
    (CLUSTER_NAME = N'SQLAGCluster',
     AUTOMATED_BACKUP_PREFERENCE = SECONDARY,   -- backups run on secondary (DR)
     DB_FAILOVER = ON)                         -- automatic fail‑over
FOR DATABASE [MyDB]
REPLICA
    ON N'SQL01' 
        WITH 
        (ENDPOINT_URL = N'TCP://SQL01.domain.com:5022',
         AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
         FAILOVER_MODE = AUTOMATIC,
         PRIMARY_ROLE (ALLOW_CONNECTIONS = READ_WRITE),
         SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY)),
    N'SQL02' 
        WITH 
        (ENDPOINT_URL = N'TCP://SQL02.domain.com:5022',
         AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
         FAILOVER_MODE = AUTOMATIC,
         PRIMARY_ROLE (ALLOW_CONNECTIONS = READ_WRITE),
         SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY)),
    N'SQLDR' 
        WITH 
        (ENDPOINT_URL = N'TCP://SQLDR.domain.com:5022',
         AVAILABILITY_MODE = ASYNCHRONOUS_COMMIT,
         FAILOVER_MODE = MANUAL,
         PRIMARY_ROLE (ALLOW_CONNECTIONS = READ_WRITE),
         SECONDARY_ROLE (ALLOW_CONNECTIONS = READ_ONLY));
GO
```

- The **primary** and **second site** replicas use **SYNCHRONOUS_COMMIT** with **AUTOMATIC** fail‑over for HA.
- The **DR replica** uses **ASYNCHRONOUS_COMMIT** and **MANUAL** fail‑over (no data loss guarantee).

> If you prefer the SSMS wizard, right‑click **Availability Groups** → **New Availability Group…** – the wizard follows the same steps and shows the same options you just scripted.

---

## 9. Join the Secondary Replicas

On each secondary node execute:

sql

```sql
ALTER AVAILABILITY GROUP [AG_HA_DR] JOIN;
GO
```

SQL Server will automatically bring the restored databases into the AG and start data synchronization.

---

## 10. Create an Availability Group Listener

**Listener basics** (name, TCP port, static IP, DNS).

sql

```sql
-- Run on the primary replica (or any replica that currently hosts the AG)
CREATE AVAILABILITY GROUP LISTENER N'AGListener'
    WITH (DNS_NAME = N'AGListener.domain.com',
          PORT = 1433,
          IPADDRESS = (N'10.0.1.10', N'255.255.255.0'));
GO
```

- Use a **static IP** when you have a single subnet; for multi‑subnet deployments reserve an IP per subnet.
- The listener’s DNS name must be unique in the domain16(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/create-or-configure-an-availability-group-listener-sql-server?view=sql-server-ver17 "learn.microsoft.com").

**Client‑side tip** – always add `MultiSubnetFailover=True` to the connection string. This tells the driver to query the listener’s DNS record only once and to fail‑over instantly.

---

## 11. Verify the Configuration

|Check|Command / Action|Expected result|
|---|---|---|
|**AG health**|`SELECT * FROM sys.dm_hadr_availability_group_states;`|All replicas **synchronizing** or **joined**.|
|**Listener resolution**|`ping AGListener.domain.com` _or_ `nslookup`|Returns the current active IP.|
|**Fail‑over test**|In SSMS → **AG → Failover…** (or `ALTER AVAILABILITY GROUP [AG_HA_DR] FAILOVER;`)|Primary role moves to the selected secondary, listener IP moves accordingly.|
|**Read‑only routing**|Connect with `ApplicationIntent=ReadOnly` and verify connections land on a secondary.|Query runs on secondary replica.|
|**Backup preference**|Look at `sys.availability_replicas.backup_priority`.|DR replica (secondary) has highest priority (0) if you selected _Prefer Secondary_.|
|**Cluster resources**|In **Failover Cluster Manager** check the **AG role**, **listener**, and **quorum** status.|All resources online.|

---

## 12. Ongoing Operations & Day‑2 Tasks

|Task|How to do it|Why it matters|
|---|---|---|
|**Add a new replica** (e.g., a third DR node)|Create endpoint → Restore backup → `ALTER AVAILABILITY GROUP … JOIN`.|Increases redundancy & capacity.|
|**Rolling patch / upgrade**|Use **SQL Server Upgrade Wizard** or **PowerShell** to bring each node offline one‑by‑one. Fail‑over to the node you are patching, apply CU, reboot, then bring it back as secondary.|Zero‑downtime maintenance.|
|**Change fail‑over mode** (e.g., from Automatic to Manual for a site)|`ALTER AVAILABILITY REPLICA ON 'SQLDR' WITH (FAILOVER_MODE = MANUAL);`|Aligns with DR policy (no automatic fail‑over across WAN).|
|**Monitor health**|Use **Always On Dashboard** in SSMS; also DMVs `sys.dm_hadr_*` and **SQL Server Agent alerts** for events `AG_PRIMARY_ROLE_CHANGED`, `AG_FAILOVER`.|Early detection of latency, quorum loss, or replica desync.|
|**Backup strategy**|Schedule full backups on the secondary (using the backup preference you set) and log backups on the primary. Verify `RESTORE VERIFYONLY`.|Protects data and satisfies RPO.|
|**Security hardening**|Enable **Transparent Data Encryption (TDE)** for databases, **Always Encrypted** for sensitive columns, and **Encrypt Connection (TLS)** for all client traffic.|Meets compliance and protects data in‑flight and at‑rest.|
|**Disaster‑recovery test**|Simulate a site loss: shut down the primary site’s nodes, force the DR replica to become primary via `ALTER AVAILABILITY GROUP … FAILOVER`. Verify application connectivity, then fail back.|Proves that your DR plan works and documents the steps.|
|**Log shipping / snapshot backup** (optional)|Configure a secondary **log‑shipping** job as an additional DR layer (useful when the DR replica is in a different Azure region with no WSFC connectivity).|Adds a safety net if the WSFC itself cannot be reached.|

---

## 13. Quick Reference Cheat‑Sheet (PowerShell / T‑SQL snippets)

|Action|PowerShell / T‑SQL|Comment|
|---|---|---|
|**Create WSFC**|`New-Cluster -Name SQLAGCluster -Node SQL01,SQL02 -StaticAddress 10.0.0.10`|Adjust node names / IPs.|
|**Enable Always On**|`Enable-SqlAlwaysOn -Path SQLSERVER:\SQL\SQL01\DEFAULT`|Run on every node.|
|**Create endpoint**|`CREATE ENDPOINT HadrEndpoint AS TCP (LISTENER_PORT = 5022) FOR DATABASE_MIRRORING (ROLE = ALL); ALTER ENDPOINT HadrEndpoint STATE = STARTED;`|Same on each instance.|
|**Create AG (T‑SQL)**|See script in §8.|Adjust replica names, modes, backup preference.|
|**Join secondary**|`ALTER AVAILABILITY GROUP [AG_HA_DR] JOIN;`|Run on each secondary.|
|**Create listener**|`CREATE AVAILABILITY GROUP LISTENER N'AGListener' WITH (DNS_NAME = N'AGListener.domain.com', PORT = 1433, IPADDRESS = (N'10.0.1.10', N'255.255.255.0'));`|Use static IP or multi‑subnet list.|
|**Manual fail‑over**|`ALTER AVAILABILITY GROUP [AG_HA_DR] FAILOVER;`|Use for testing or DR.|
|**Set read‑only routing**|`ALTER AVAILABILITY GROUP [AG_HA_DR] MODIFY REPLICA ON N'SQL02' WITH (PRIMARY_ROLE (READ_ONLY_ROUTING_URL = N'TCP://SQL02.domain.com:1433'));`|Add to each secondary.|
|**Check HA status**|`SELECT ag.name, ar.replica_server_name, ars.role_desc, ars.connected_state_desc FROM sys.availability_groups ag JOIN sys.availability_replicas ar ON ag.group_id = ar.group_id JOIN sys.dm_hadr_availability_replica_states ars ON ar.replica_id = ars.replica_id;`|Quick health view.|

---

## 14. Troubleshooting Common Issues

|Symptom|Likely cause|Fix|
|---|---|---|
|**Listener DNS does not move**|`RegisterAllProvidersIP` left at default 1 in a multi‑subnet cluster, and client connection strings lack `MultiSubnetFailover=True`.|Set `RegisterAllProvidersIP = 0` on the listener resource (PowerShell) or recreate the listener with the correct setting. See “RegisterAllProvidersIP” discussion18(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/create-or-configure-an-availability-group-listener-sql-server?view=sql-server-ver17 "learn.microsoft.com").|
|**Replica stuck in **SYNCHRONIZING** forever**|Network latency, blocked firewall port 5022, or mismatched endpoint URLs.|Verify connectivity (`telnet <replica> 5022`), ensure same endpoint port, and check WSFC event logs.|
|**Fail‑over does not happen automatically**|Replica is **ASYNCHRONOUS** or **FAILOVER_MODE = MANUAL**.|Switch to `SYNCHRONOUS_COMMIT` and `FAILOVER_MODE = AUTOMATIC` for the replicas that must auto‑fail‑over.|
|**Backup runs on primary even though “Prefer Secondary” is set**|The secondary replica is offline or not **synchronized**.|Wait for synchronization, or force a manual backup on secondary.|
|**AG resource repeatedly stops**|Insufficient quorum (e.g., a 2‑node cluster without a witness).|Add a Cloud or File‑share witness.|

---

## 15. Checklist for Production Go‑Live

|✔️ Item|Confirmation|
|---|---|
|WSFC validated, quorum configured, all nodes online.||
|SQL Server instances patched, time‑synchronized (NTP).||
|Always On feature enabled on **every** instance (IsHadrEnabled = 1).|`SELECT SERVERPROPERTY('IsHadrEnabled');`|
|Endpoints created, listening on port 5022, firewall open.||
|Full backup restored on every secondary with **NORECOVERY**.||
|Availability Group created with correct replica modes and backup preference.||
|Listener created, DNS resolves, `MultiSubnetFailover=True` in client strings.||
|Manual fail‑over tested and verified on both HA and DR replicas.||
|Monitoring alerts (SQL Agent, Always On Dashboard, Windows Event Logs) configured.||
|Backup jobs scheduled on the replica(s) you selected, and backup restores verified.||
|Documentation of the fail‑over / fail‑back procedures stored in a run‑book.||

---

### TL;DR – One‑page runbook

1. **Plan** (nodes, sync/async, quorum, network, backup preference).
2. **Prep** (AD, service accounts, disks, firewall, WSFC validated).
3. **Install** SQL Server on each node, apply latest CU.
4. **Enable** Always On (SQL Config Manager or PowerShell).
5. **Create** WSFC endpoint (TCP 5022) on every instance.
6. **Backup** primary DB → **Restore** with NORECOVERY on each secondary.
7. **CREATE AVAILABILITY GROUP** with sync replicas for HA & async replica for DR (script in §8).
8. **JOIN** each secondary (`ALTER AVAILABILITY GROUP … JOIN`).
9. **CREATE LISTENER** (static IP, DNS name).
10. **Test** – ping listener, run a manual fail‑over, query read‑only routing.
11. **Configure** backups, monitoring, read‑only routing, and security.
12. **Document** the fail‑over / fail‑back steps and schedule regular DR drills.

Follow the steps above and your SQL Server installation will have **continuous availability within the primary site** and a **disaster‑recovery replica ready in the remote site**, both managed automatically by the Windows Server Failover Cluster and SQL Server Always On Availability Groups.  

---

**All commands and UI actions are taken from Microsoft’s official documentation and the step‑by‑step tutorial that illustrates the exact UI clicks and T‑SQL statements**20(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/prereqs-restrictions-recommendations-always-on-availability?view=sql-server-ver17 "learn.microsoft.com")21(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/enable-and-disable-always-on-availability-groups-sql-server?view=sql-server-ver17 "learn.microsoft.com")23(https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/create-an-availability-group-transact-sql?view=sql-server-ver17 "learn.microsoft.com")24(https://www.sqlshack.com/configuring-a-sql-server-alwayson-high-availability-group/ "www.sqlshack.com"). Feel free to copy the snippets verbatim, adapt the server/instance names, and you’ll have a production‑ready Always On HA/DR deployment.
