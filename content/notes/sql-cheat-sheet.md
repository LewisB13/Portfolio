---
title: SQL Cheat Sheet
date: 2026-11-06T13:19:00
category: Cheatsheets
tags: []
visibility: ''
---

# **SQL Server Cheat Sheet**

Here is your ultimate **Microsoft SQL Server (SQL) Cheat Sheet**. Whether you are administering databases, managing users and permissions, troubleshooting performance, or preparing for a security audit, this guide covers the essential concepts, architecture, and everyday SQL commands you need.

## **1. SQL Server Architecture & Core Concepts**

Understanding how SQL Server structures and stores data is crucial for effective database administration.

- **Instances:** An installation of SQL Server running on a server. A single server can host multiple SQL Server instances.
- **Databases:** Containers that store related data, objects, and database configurations.
- **Tables:** The fundamental storage structures consisting of rows and columns.
- **Schemas:** Logical containers used to organize database objects and manage permissions (e.g., `dbo`, `Sales`, `HR`).
- **Views:** Virtual tables based on saved SQL queries.
- **Stored Procedures:** Reusable SQL code stored in the database.
- **Functions:** Reusable routines that return a value or table.
- **Indexes:** Structures that improve data retrieval performance.
- **Transactions:** Groups of SQL operations treated as a single unit of work.
- **Primary Keys:** Uniquely identify each record in a table.
- **Foreign Keys:** Establish relationships between tables.

### **SQL Server System Databases**

| Database | Purpose |
| --- | --- |
| `master` | Stores instance-level configuration and metadata. |
| `model` | Template used when creating new databases. |
| `msdb` | Stores SQL Agent jobs, backup history and maintenance plans. |
| `tempdb` | Stores temporary objects and intermediate results. |
| `Resource` | Contains SQL Server system objects. |

## **2. SQL Server Security & Authentication**

SQL Server supports two primary authentication methods.

### **Windows Authentication**

- Uses Active Directory accounts and groups.
- Supports integrated Windows authentication.
- Recommended where possible.
- Allows centralized identity management.

### **SQL Server Authentication**

- Uses SQL Server-specific usernames and passwords.
- Requires credentials managed within SQL Server.
- Commonly used for application connections where Windows authentication isn't available.

### **Security Hierarchy**

SQL Server security operates across several levels:

1. **Server Logins:** Allow users to authenticate to a SQL Server instance.
2. **Database Users:** Grant access to individual databases.
3. **Schemas:** Organize objects and permissions.
4. **Database Roles:** Group database permissions.
5. **Permissions:** Control access to objects and operations.

## **3. Essential SQL Server Commands**

### **Login & User Management**

```plain
-- Create a SQL Server login
CREATE LOGIN jdoe
WITH PASSWORD = 'StrongPassword123!';

-- Create a Windows login using Active Directory
CREATE LOGIN [DOMAIN\jdoe]
FROM WINDOWS;

-- Create a database user
USE CompanyDB;
CREATE USER jdoe FOR LOGIN jdoe;

-- View database users
SELECT name, type_desc, create_date
FROM sys.database_principals;

-- View SQL Server logins
SELECT name, type_desc, is_disabled
FROM sys.server_principals;

-- Disable a login
ALTER LOGIN jdoe DISABLE;

-- Enable a login
ALTER LOGIN jdoe ENABLE;

-- Change a login password
ALTER LOGIN jdoe
WITH PASSWORD = 'NewStrongPassword456!';
```

### **Group & Role Management**

```plain
-- Create a database role
CREATE ROLE Finance_Dept;

-- Add a user to a database role
ALTER ROLE Finance_Dept
ADD MEMBER jdoe;

-- List members of a database role
SELECT
    RoleName = r.name,
    MemberName = m.name
FROM sys.database_role_members rm
JOIN sys.database_principals r
    ON rm.role_principal_id = r.principal_id
JOIN sys.database_principals m
    ON rm.member_principal_id = m.principal_id
ORDER BY RoleName, MemberName;

-- Grant SELECT permission
GRANT SELECT ON SCHEMA::Sales TO Finance_Dept;

-- Revoke SELECT permission
REVOKE SELECT ON SCHEMA::Sales FROM Finance_Dept;
```

### **Database Management**

```plain
-- Create a database
CREATE DATABASE CompanyDB;

-- List all databases
SELECT name, state_desc, create_date
FROM sys.databases;

-- Switch database
USE CompanyDB;

-- Get database size information
EXEC sp_spaceused;

-- Rename a database
ALTER DATABASE CompanyDB
MODIFY NAME = CompanyDB_Archive;

-- Set database to read-only
ALTER DATABASE CompanyDB
SET READ_ONLY;

-- Set database to read-write
ALTER DATABASE CompanyDB
SET READ_WRITE;
```

### **Table & Data Management**

```plain
-- Create a table
CREATE TABLE Employees (
    EmployeeID INT IDENTITY(1,1) PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50),
    Salary DECIMAL(10,2),
    HireDate DATE
);

-- Insert a record
INSERT INTO Employees
(FirstName, LastName, Department, Salary, HireDate)
VALUES
('John', 'Doe', 'Finance', 45000, GETDATE());

-- Retrieve all records
SELECT * FROM Employees;

-- Find employees in Finance
SELECT *
FROM Employees
WHERE Department = 'Finance';

-- Update a record
UPDATE Employees
SET Salary = 50000
WHERE EmployeeID = 1;

-- Delete a record
DELETE FROM Employees
WHERE EmployeeID = 1;
```

### **SQL Server Instance & Performance Management**

```plain
-- Find SQL Server version
SELECT @@VERSION;

-- Get server name
SELECT @@SERVERNAME;

-- Find current database
SELECT DB_NAME();

-- Find active sessions
SELECT
    session_id,
    login_name,
    host_name,
    program_name,
    status
FROM sys.dm_exec_sessions
WHERE is_user_process = 1;

-- Find currently running requests
SELECT
    session_id,
    status,
    command,
    cpu_time,
    total_elapsed_time
FROM sys.dm_exec_requests;

-- Find index fragmentation
SELECT
    OBJECT_NAME(ips.object_id) AS TableName,
    i.name AS IndexName,
    ips.avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats(
    DB_ID(), NULL, NULL, NULL, 'LIMITED'
) ips
JOIN sys.indexes i
    ON ips.object_id = i.object_id
    AND ips.index_id = i.index_id;
```

## **4. SQL Server Backup & Recovery**

Backups are essential for protecting business-critical data.

```plain
-- Full database backup
BACKUP DATABASE CompanyDB
TO DISK = 'C:\Backups\CompanyDB_Full.bak'
WITH INIT, COMPRESSION, STATS = 10;

-- Differential backup
BACKUP DATABASE CompanyDB
TO DISK = 'C:\Backups\CompanyDB_Diff.bak'
WITH DIFFERENTIAL, COMPRESSION;

-- Transaction log backup
BACKUP LOG CompanyDB
TO DISK = 'C:\Backups\CompanyDB_Log.trn'
WITH COMPRESSION;

-- Verify backup integrity
RESTORE VERIFYONLY
FROM DISK = 'C:\Backups\CompanyDB_Full.bak';

-- Restore database
RESTORE DATABASE CompanyDB
FROM DISK = 'C:\Backups\CompanyDB_Full.bak'
WITH RECOVERY, REPLACE;
```

_Note: Backup paths refer to the SQL Server machine, not necessarily your local computer. Test restores regularly and use an appropriate recovery model before relying on transaction log backups._

## **5. SQL Server Security & Maintenance Best Practices**

- **Principle of Least Privilege:** Never use `sysadmin` for everyday database operations. Give users only the permissions they require.
- **Windows Authentication:** Prefer Active Directory-integrated authentication where practical.
- **Role-Based Access Control:** Assign permissions to database roles rather than individual users.
- **Strong Password Policies:** Enforce complex passwords and appropriate account lockout policies.
- **Regular Backups:** Schedule full, differential, and transaction log backups according to recovery requirements.
- **Patch Management:** Keep SQL Server updated with supported security patches and cumulative updates.
- **Encryption:** Use Transparent Data Encryption (TDE) and TLS where appropriate.
- **Auditing:** Monitor login attempts, permission changes, and sensitive database operations.
- **Index Maintenance:** Monitor fragmentation and query performance before performing index maintenance.
- **Integrity Checks:** Run regular database consistency checks.

```plain
-- Check database integrity
DBCC CHECKDB('CompanyDB');

-- View database recovery model
SELECT
    name,
    recovery_model_desc
FROM sys.databases;

-- View database permissions
SELECT
    USER_NAME(grantee_principal_id) AS UserName,
    permission_name,
    state_desc,
    OBJECT_NAME(major_id) AS ObjectName
FROM sys.database_permissions;

-- View failed login configuration/auditing
-- Review SQL Server Audit and the SQL Server error log.
```

## **6. Essential SQL Server Concepts to Remember**

| Concept | Purpose |
| --- | --- |
| ACID | Ensures transaction reliability. |
| JOIN | Combines data from multiple tables. |
| GROUP BY | Groups records for aggregation. |
| HAVING | Filters aggregated results. |
| CTE | Creates temporary named query results. |
| Index | Improves data retrieval. |
| Trigger | Executes automatically after specified database events. |
| Stored Procedure | Stores reusable SQL logic. |
| Execution Plan | Shows how SQL Server executes a query. |
| Deadlock | Occurs when transactions block each other in a cycle. |
| Normalisation | Reduces unnecessary data duplication. |
| Replication | Distributes data between SQL Server instances. |
| Always On | Provides high availability and disaster recovery capabilities. |

## **7. Active Directory vs SQL Server Quick Comparison**

Since AD and SQL Server have different administrative structures, here's how their concepts compare.

| Active Directory | SQL Server Equivalent |
| --- | --- |
| Forest | SQL Server environment (not a direct equivalent) |
| Domain | SQL Server instance security boundary (not identical) |
| OU | Schema (organizational comparison only) |
| User Account | Login / Database User |
| Security Group | Server Role / Database Role |
| Group Policy | SQL Server Configuration / Policy-Based Management |
| Domain Controller | SQL Server instance (not equivalent) |
| FSMO Roles | No direct equivalent |
| SID | Security Identifier |
| AD Replication | Database Replication / Availability Groups |
