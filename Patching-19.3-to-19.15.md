## Patching
Patching is the process of applying software updates in order to fix bugs, address security issues, and improve database stability and performance.

## High Level Steps
In this ACTIVITY i will apply patch 19.3 to 19.15. Complete activity is divided into three SECTION.
1. Pre-Patching Checklist
2. Patching 
3. Post-Patching Checklist

## Pre-request
In order to apply patch 19.5, we should have RU 19.5 patch inside local machine. Visit My Oracle Support to download RU 19.5 patch.

## SECTION 1 :  Pre-Patching Checklist

```sql
-- check database current version
SELECT banner_full FROM v$version;

-- check for erros
find /u01 -name alert*.log
tail -50f 

-- Check for OPatch version
$ORACLE_HOME/OPatch/opatch version

-- Check for OPatch lsinventory  version 
$ORACLE_HOME/OPatch/opatch lsinventory

-- List of patches that has applied recently At OS Level
$ORACLE_HOME/OPatch/opatch lspatches

-- check last patch applied at DB Layer
SELECT patch_id,
       patch_type,
       action,
       status,
       action_time,
       description
FROM dba_registry_sqlpatch
ORDER BY action_time;


-- Take Backup and validate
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


--  Check for Invalid object
SELECT COUNT(*) AS invalid_count
FROM all_objects
WHERE status = 'INVALID';

-- Check with Owner name and Object 
SELECT 
  owner, object_type, object_name, status
FROM dba_objects
WHERE status = 'INVALID'
ORDER BY owner, object_type, object_name;
 
 -- If any invalid objects arises run 
 EXEC UTL_RECOMP.RECOMP_SERIAL('SCHEMA_NAME');

@?/rdbms/admin/utlrp.sql

-- Check FRA Utilization
-- Atleast 8-9GB space must exists

SELECT 
 name, 
 space_limit/1024/1024/1024 AS limit_gb, 
 space_used/1024/1024/1024 AS used_gb, 
 space_reclaimable/1024/1024/1024 AS reclaimable_gb
 FROM v$recovery_file_dest;
```


![img](assets/images/patch-19.15/1.png)
![img](assets/images/patch-19.15/2.png)
![img](assets/images/patch-19.15/3.png)
![img](assets/images/patch-19.15/4.png)
![img](assets/images/patch-19.15/5.png)
![img](assets/images/patch-19.15/6.png)
![img](assets/images/patch-19.15/7.png)
![img](assets/images/patch-19.15/8.png)
![img](assets/images/patch-19.15/9.png)



## SECTION 2 : Patching

Now unzip patch at OS Level. Go inside 33859214 directory and open Readme.html file. <br>
This Readme.html file will guide about patch zip, What will it contains after unziped. Match the directory structure.<br>

At About Combo Patch Line **Patch 33803476 - Database Grid Infrastructure Apr 2022 Release Update 19.15.0.0.220419 --> RAC-Rolling Installable** confirms that for 19.15 patch  lies inside **33803476 Patch*


###  2.1.1 Patch Installation Prerequisites


#### 2.1.1.1 OPatch Utility Information
From Readme.html file we came to know that You must use the OPatch utility version 12.2.0.1.29 or later to apply this patch.

```bash
# Check for OPatch utility version :
$ORACLE_HOME/OPatch/opatch version

# Our Current OPatch version : 12.2.0.1.17 so need to upgrade to 12.2.0.1.29
```
![img](assets/images/patch-19.15/11.png)

**Solution : Upgrade OPatch version**

Download Latest OPatch : `p6880880_190000_Linux-x86-64.zip` from my oracle support.

```bash

# Backup Existing OPatch version
cd $ORACLE_HOME
ls -ltrh | grep OPatch

mv OPatch OPatch_bkp

su - root
cd /media/sf_Software/
cp p6880880_190000_Linux-x86-64.zip /u02
chown -R oracle:oinstall p6880880_190000_Linux-x86-64.zip
chmod -R 775 p6880880_190000_Linux-x86-64.zip


# Unzip
su - oracle
cd /u02
unzip unzip p6880880_190000_Linux-x86-64.zip 

# Copy OPatch to ORACLE HOME location
cd /u02
mv OPatch/ /u01/app/oracle/product/19.0.0/dbhome_1/
ls -ltr

# Check Opatch version
$ORACLE_HOME/OPatch/opatch version

```
Now OPatch version is upgraded to OPatch Version: 12.2.0.1.30

![img](assets/images/patch-19.15/12.png)
![img](assets/images/patch-19.15/13.png)


#### 2.1.1.2 Validation of Oracle Inventory
```bash
# Verify Oracle Inventory 
$ORACLE_HOME/OPatch/opatch lsinventory

```

#### 2.1.1.3 Download and Unzip the Patch

```bash
# Create Directory where patches will store
su - root 
mkdir -p /u02/stages/patches/

# Copy

cd /media/sf_Software/
cp p33859214_190000_Linux-x86-64 /u02/stage/patches/


# Unzip
su - oracle
cd /u02/stages/patches/
unzip p33859214_190000_Linux-x86-64    

```
![img](assets/images/patch-19.15/10.png)

#### 2.1.1.4 Run OPatch Conflict Check
With Reference to Readme.html file, For Oracle home(Oracle), as home user run following scripts

```bash
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u02/stages/patches/33859214/33803476/33806152
$ORACLE_HOME/OPatch/opatch prereq CheckConflictAgainstOHWithDetail -phBaseDir /u02/stages/patches/33859214/33803476/33815596

```
![img](assets/images/patch-19.15/14.png)
![img](assets/images/patch-19.15/15.png)

#### 2.1.1.5 Run OPatch System Space Check

With Reference to Readme.html file,For Oracle home, as home user(Oracle):

```bash

# Create file
vi /tmp/patch_list_dbhome.txt
# Add this 
/u02/stages/patches/33859214/33803476/33806152
/u02/stages/patches/33859214/33803476/33815596

# Run OPatch command to check if enough free space is available in the Oracle home:
ls -ltr /tmp/patch_list_dbhome.txt
$ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt
```

![img](assets/images/patch-19.15/16.png)


#### 2.1.6 Patch Installation

Among three cases, CASE 3 Single Instance we have to see and refer.

```bash
# Shutdown database
SHUTDOWN IMMEDIATE

# Stop Listeners
ps -ef | grep tns
lsnrctl stop

# Check if any Backgroup process accessing ORACLE HOME
lsof | grep "/u01/app/oracle/product/19.0.0/dbhome_1"

# Apply patch

cd /u02/stages/patches/33859214/33803476/33806152
$ORACLE_HOME/OPatch/opatch apply
```

![img](assets/images/patch-19.15/17.png)
![img](assets/images/patch-19.15/18.png)
![img](assets/images/patch-19.15/19.png)


## SECTION : Post Validation 

```sql
-- CHECK FOR INVENTORY
$ORACLE_HOME/OPatch/opatch lsinventory

-- Start Database
sqlplus / as sysdba
SELECT name, open_mode , cdb FROM v$database;

-- OPEN ALL PDBS 
ALTER PLUGGABLE DATABASE all OPEN;

-- Apply Datapatch verbose
exit
$ORACLE_HOME/OPatch/datapatch -verbose


-- Verify Patch using dba_registry_sqlpatch
SELECT patch_id,
       patch_type,
       action,
       status,
       action_time,
       description
FROM dba_registry_sqlpatch
ORDER BY action_time;

-- Start Listener
LSNRCTL status;


-- Validate Invalid Objects
SELECT COUNT(*) AS invalid_objects
FROM dba_objects
WHERE status='INVALID';

-- Run to fix invalid Objects 
@?/rdbms/admin/utlrp.sql

```
![img](assets/images/patch-19.15/20.png)
![img](assets/images/patch-19.15/21.png)
![img](assets/images/patch-19.15/22.png)
![img](assets/images/patch-19.15/23.png)
![img](assets/images/patch-19.15/24.png)