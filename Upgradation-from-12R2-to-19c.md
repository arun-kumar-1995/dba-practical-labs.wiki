
In this Activity I will be Upgrading Oracle Binaries from **12.2.0.1** to **19.3.0** version. 

## Upgradation
It is the process of **changing** current Oracle software from a lower release to a higher supported release.For Example Upgrading 12R2 Oracle to 19c.<br> 
Upgradation helps to use new features, fix security  issue, better performance and to get long term support from oracle.

## Pre-request
- You must have target Oracle binaries installed on server.
- Must Raise an **Service Request(SR)** from **MY ORACLE SUPPORT (MOS)** to interact and become part of upgrade activity.

## High Level Steps

1. Pre Upgradation Steps
2. Downtime Steps
3. Post Upgration 


## Section 1 : Pre Upgradation Steps

### STEP 1: Confirm Upgrade path
First, verify whether the **current database version can be directly upgraded to the target version**.<br>
For example, if the target is **19c**, direct upgrade is supported from:
 - **11.2.0.4**
 - **12.1.0.2**
 - **12.2.0.1**
 - **18c**

Note: If direct upgrade is not supported, we must plan an intermediate upgrade path.

### Step 2 : Check for open mode and version of Source database
parameter such as what is name, open mode, version of the database. 

```sql

SELECT name, open_mode, database_role FROM v$database;
SELECT banner FROM v$version;
SELECT version FROM v$instance;

```

### Step 3: Check  Archive log and Flashback is enabled

```sql
-- For Archive log
SELECT log_mode FROM v$archive_log;
-- Flashback 
SELECT flashback_on FROM v$database;

```
### Step 4 : Check database health
I will check for Invalid Objects, Any error using alert logs ,  Any Jobs currently running

```sql
-- Check for any error inside database
exit
find /u01 -name alert*.log
tail -50f <alert log>


-- Invalid Object check
SELECT COUNT(*) AS invalid_count
FROM all_objects
WHERE status = 'INVALID';

-- Check with Owner name and Object 
SELECT 
  owner, object_type, object_name, status
FROM dba_objects
WHERE status = 'INVALID'
ORDER BY owner, object_type, object_name;

-- Run UTLRP
@?/rdbms/admin/utlrp.sql


-- Check for Any Jobs running 
ps -ef | grep rman

SELECT
    SESSION_KEY,
    INPUT_TYPE,
    STATUS,
    START_TIME,
    END_TIME,
    OUTPUT_DEVICE_TYPE
FROM V$RMAN_BACKUP_JOB_DETAILS
ORDER BY START_TIME DESC;

-- For IMPDP AND EXPDB
ps -ef | grep expdp
ps -ef | grep impdp

SELECT
    OWNER_NAME,
    JOB_NAME,
    OPERATION,
    JOB_MODE,
    STATE
FROM DBA_DATAPUMP_JOBS;

```

### Step 5 : Check for Last Patch Applied at DB level 
I will check using db_resistry_sqlpatch. and If latest patch is not available then first apply latest patch.

```sql
SELECT patch_id,
       patch_type,
       action,
       status,
       action_time,
       description
FROM dba_registry_sqlpatch
ORDER BY action_time;
```


### Step 6: Review Recycle bin 
If any data exists inside Recycle bin must PURGE IT.

```sql
--Check for objects
SELECT COUNT(*) FROM dba_recyclebin;

-- PURGE
PURGE dba_recyclebin;

```

### Step 7: Note Time Zone

```sql
SELECT * FROM v$timezone_file;
```

### Step 8: Check Database size
Database size must be same before and after upgradation.

```sql
SELECT 
ROUND(SUM(bytes)/1024/1024/1024,2) db_size_gb
FROM dba_data_files;
```

### Step 9: Current FRA utilization
We check FRA because during upgrade huge amount of logs will be generated so there must be enough space inside FRA.
```sql

SELECT 
 name, 
 space_limit/1024/1024/1024 AS limit_gb, 
 space_used/1024/1024/1024 AS used_gb, 
 space_reclaimable/1024/1024/1024 AS reclaimable_gb
 FROM v$recovery_file_dest;
```


### Step 10: Take Backup and validate
Must take backup of datafile, Control file, SPFILE and Archive logs.

```sql
archive log list
rman target /
rman> backup database plus archivelog;

-- Validate Backup
 COL START_TIME FOR A20
 COL END_TIME FOR A20
 
 SELECT 
   session_key,  input_type, status,
	 to_char(START_TIME,'mm/dd/yy hh24:mi') start_time,
	 to_char(END_TIME,'mm/dd/yy hh24:mi') end_time,
	 elapsed_seconds/3600 hrs 
 FROM  V$RMAN_BACKUP_JOB_DETAILS
 ORDER BY session_key;

```
### Step 11: Take AWR Report. 
Must generate awr report to match performanc of the dataabse after Upgradation.

```sql
cd $ORACLE_HOME/rdbms/admin
SQL> @awrrpt.sql
```

### Step 12: Review initialization parameters
Using  Parameter file i will review parameter that needs to be changed  on target version, depreciated parameter and parameter holding older ORACLE HOME Location.

```sql
SHOW PARAMETER compatible;
SHOW PARAMETER processes;
SHOW PARAMETER memory;
SHOW PARAMETER sga;
SHOW PARAMETER pga;
SHOW PARAMETER audit;
SHOW PARAMETER shared_pool;
SHOW PARAMETER db_cache;
SHOW PARAMETER large_pool;
```

### Step 13: Copy Useful file to TARGET Server

Must copy file such as 
 - password file, 
 - tnsname.ora
 - listener.ora file
 password file contains passord for sys user and listener and tnsname contains client connection string and service registered.


### STEP 14 : Will Create GRP 
Before **Oracle 11g** version,  we have to maually create GRP. After 11g Version this is automatically taken care by oracle itself.

```sql
CREATE RESTORE POINT before_19c_upgrade GUARANTEE FLASHBACK DATABASE;
```

### Step 15:  Check for High Availability for Oracle
