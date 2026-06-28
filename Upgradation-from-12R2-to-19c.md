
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
SELECT log_mode FROM v$database;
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
  session_key, input_type, status, start_time, end_time,
  output_device_type
FROM v$rman_backup_job_details
ORDER BY start_time DESC;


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
col name format a20;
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
SHOW all;

-- configure control file autobackup
CONFIGURE CONTROLFILE AUTOBACKUP ON;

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

## Section 2 : Upgradation Steps
Ask Application team to stop the application

### STEP 1 : Validate If Application is stop
To validate i will check for long running transaction and active session

```sql
COLUMN sid FORMAT 9999
COLUMN serial# FORMAT 999999
COLUMN oracle_user FORMAT A20
COLUMN session_status FORMAT A10
COLUMN os_user FORMAT A15
COLUMN client_machine FORMAT A25
COLUMN application_program FORMAT A25
COLUMN app_module FORMAT A33

-- Check for Active sesion
SELECT
    s.sid,
    s.serial#,
    s.username  AS oracle_user,
    s.status    AS session_status,
    s.osuser    AS os_user,
    s.machine   AS client_machine,
    s.program   AS application_program,
    s.module    AS app_module
FROM v$session s
WHERE s.username IS NOT NULL 
  AND status='ACTIVE';

-- Check for long Runnging Sessios
SELECT 
  sid, opname, totalwork, sofar,
  ROUND(sofar/totalwork*100,2) pct_done,
  time_remaining,
  ROUND(time_remaining/60,2) min_remaining
FROM v$session_longops
WHERE time_remaining > 0
ORDER BY start_time DESC;

```

### Step 2: Purge Recycle Bin
```sql

SELECT COUNT(*) AS  FROM dba_recyclebin;
PURGE dba_recyclebin;

```
### Step 3: Directory Creation
Create Directory where all upgrade logs exists

```bash
su - root
cd /u02
mkdir upgrade_to_19c
mkdir -p /u02/upgrade_to_19c/global_logs

```

### Step 4: Check java version
Check for Java version required of upgradation
```bash
java -version

```

### Step 5: Create Config file

```bash
# Find location of autoupgrade utility
find /u02 -name 'autoupgrade.jar'

java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config

mv create_sample_config arun.cfg 
vi arun.cfg

SHOW PARAMETER name;
cat /etc/oratab
mkdir -p /u02/upgrade_to_19c/arun_upgrade_logs
```
### Step 6: Run Different Modes of Upgrade
From 12 Environment, run  19c Upgradation steps
```bash
# FOR ANALYZE MODE
java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config arun.cfg
-mode ANALYZE

# FOR FIXUPS
java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config arun.cfg
-mode FIXUPS

# FOR DEPLOY
java -jar /u02/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config arun.cfg
-mode DEPLOY

```


## Section 3: Post Upgrade Steps

### Step 1: Confirm database is up and running

```bash
ps -ef | grep pmon

SELECT instance_name, status FROM v$instance;
SELECT name, open_mode, cdb FROM v$database;
SELECT log_mode FROM v$database;
SELECT banner FROM v$version;

```
### Step 2:  Check for Alert log

```bash
find /u02 -name alert*.log
tail -50f <alert log>

```

### Step 3: Validate Time zone
```sql
SELECT * FROM v$timezone_file
```

### Step 4: Check for Invalid Objects

```sql
SELECT COUNT(*) AS invalid_count
FROM dba_objects
WHERE status = 'INVALID';

-- Check with Owner name and Object 
SELECT 
  owner, object_type, object_name, status
FROM dba_objects
WHERE status = 'INVALID'
ORDER BY owner, object_type, object_name;

-- Run UTLRP
@?/rdbms/admin/utlrp.sql
```

### Step 5: Gather Dictionary statistics

### Step 6: validate listener status and application connectivity

```sql
-- Get all services
SELECT name , network_name FROM v$service;

-- Check Listener Status
ps -ef | grep tns
LSNRCTL> status 

-- If Not Registered
ALTER SYSTEM REGISTER;

-- Verify
LSNRCTL> status

-- check for connectivity
sqlplus sqlplus system/password@ORCL

-- check for active session
COLUMN sid FORMAT 9999
COLUMN serial# FORMAT 999999
COLUMN oracle_user FORMAT A20
COLUMN session_status FORMAT A10
COLUMN os_user FORMAT A15
COLUMN client_machine FORMAT A25
COLUMN application_program FORMAT A25
COLUMN app_module FORMAT A33

-- Check for Active sesion
SELECT
    s.sid,
    s.serial#,
    s.username  AS oracle_user,
    s.status    AS session_status,
    s.osuser    AS os_user,
    s.machine   AS client_machine,
    s.program   AS application_program,
    s.module    AS app_module
FROM v$session s
WHERE s.username IS NOT NULL 
  AND status='ACTIVE';
```

### Step 7: Take AWR Report 
Take AWR reports and compare them with the old database version baseline to check whether there is any major performance degradation after the upgrade.

```sql
cd $ORACLE_HOME/rdbms/admin
SQL> @awrrpt.sql

```

### Step 8: Check For guaranteed restore point (GRP)
Verify If GRP Exists, drop it once the upgrade is fully validate.

```sql
-- check for GRP
COL NAME FORMAT A20;
COL TIME FORMAT A20;
SELECT
    NAME,
    SCN,
    TIME,
    GUARANTEE_FLASHBACK_DATABASE,
    STORAGE_SIZE
FROM V$RESTORE_POINT;

-- If Exits Then DROP
DROP RESTORE POINT before_19c;

-- Verify After DROP
SELECT name , guarantee_flashback_database
FROM v$restore_point;
```

### Step 9: Take BACKUP
```sql
rman target /

-- Add Control file and SPFILE into Backup
CONFIGURE CONTROLFILE AUTOBACKUP ON;

-- Take Backup of database including Archive log
RMAN> backup database plus archivelog;
```

#### Verify BACKUP
```sql
 SELECT 
   session_key,  input_type, status,
	 to_char(START_TIME,'mm/dd/yy hh24:mi') start_time,
	 to_char(END_TIME,'mm/dd/yy hh24:mi') end_time,
	 elapsed_seconds/3600 hrs 
 FROM  V$RMAN_BACKUP_JOB_DETAILS
 ORDER BY session_key;

```


## Issues Faced

### LOW FRA SPACE FOUND
In one of the production upgrade activities, the database was generating a high volume of archive logs during the maintenance window.<br> 

I checked FRA usage and archive generation<br>

```sql
SHOW PARAMETER db_recovery_file_dest;
SHOW PARAMETER db_recovery_file_dest_size;

SELECT name,
       space_limit/1024/1024 AS space_limit_mb,
       space_used/1024/1024 AS space_used_mb,
       space_reclaimable/1024/1024 AS reclaimable_mb,
       number_of_files
FROM v$recovery_file_dest;
```
I resolved it by Increased FRA size.

```sql
ALTER SYSTEM SET db_recovery_file_dest_size = 50G SCOPE=BOTH
```


