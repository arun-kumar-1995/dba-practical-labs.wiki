## Q. How to set recovery file destination to '/u01/app/oracle/FRA'

```sql
-- Step 1. Get recovery parameter
SHOW PARAMETER recovery;

-- Step 2. Create Directory
mkdir -p /u01/app/oracle/FRA
ls -l /u01/app/oracle/FRA

-- Step 3. Set Recovry file destination
ALTER SYSTEM SET db_recovery_file_dest='/u01/app/oracle/FRA' SCOPE=BOTH;

-- Step 4. Verify
SELECT name, value FROM v$parameter WHERE name LIKE '%db_recovery_%'
```

![IMG](assets/images/19c-pactical/archive-log/1.png);
![IMG](assets/images/19c-pactical/archive-log/2.png);
![IMG](assets/images/19c-pactical/archive-log/3.png);

## Q. How to set recovery file destination Size to 8900MB.

To Set recovery file destination size you must define recovery destionation because recovery size is dependent on recovery destination.

```sql

-- Step 1. Check Recovery Parameter
SHOW PARAMETER recovery

-- Step 2. Set Recovery size
ALTER SYSTEM SET db_recovery_file_dest_size=8900M SCOPE=BOTH

-- Step 3. verify size
SHOW PARAMETER recovery;

```

![IMG](assets/images/19c-pactical/archive-log/1-1.png);
![IMG](assets/images/19c-pactical/archive-log/4.png);

## Q. How to enable archivelog?

```sql
-- Step 1 . Check If Database is on ARCHIVELOG Mmode
SELECT log_mode FROM v$database;

-- Step 2. If ARCHIVELOG is not Enabled then  shutdown database

SHUTDOWN DATABASE;

-- Mount database
STARTUP MOUNT;

-- Enable Arhive log
ALTER DATABASE ARCHIVELOG;

-- Open database
ALTER DATABASE OPEN;

```

![IMG](assets/images/19c-pactical/archive-log/5.png)
![IMG](assets/images/19c-pactical/archive-log/6.png)
![IMG](assets/images/19c-pactical/archive-log/7.png)

## Q. How to disable archivelog?

When Flashback Database is enabled You have to first disable flashback to disable archivelog mode because Flashback depends on archived redo logs.

```sql

-- Step 1. Check If Flashback is enabled

SELECT flashback_on FROM v$database;

-- Step 2. Shutdown database if running
SHUTDOWN IMMEDIATE

-- Step 3 . Mount Database
STARTUP MOUNT;

-- Step 4. Disable Flashback Database
ALTER DATABASE FLASHBACK OFF;

-- Step 5. Disable ARCHIVELOG mode
ALTER DATABASE NOARCHIVELOG;

-- Step 6. Open database
ALTER DATABASE OPEN


-- Step 7. Verify
SELECT log_mode FROM v$database;
```

![IMG](assets/images/19c-pactical/archive-log/8.png)
![IMG](assets/images/19c-pactical/archive-log/9.png)
![IMG](assets/images/19c-pactical/archive-log/10.png)

## Q. How to Check size of archive generation per day ?

```sql
COL SIZE  FORMAT 99999.99 HEADING 'SIZE (GB)'
COL TOTAL FORMAT 99999    HEADING 'ARCHIVE COUNT'

SELECT
    TRUNC(first_time) AS 'DATE',
    COUNT(*) AS TOTAL,
    ROUND(SUM(blocks * block_size) / 1024/1024/1024, 2) AS SIZE
FROM v$archived_log
GROUP BY TRUNC(first_time)
ORDER BY TRUNC(first_time);

```

## Q. How to check FRA Usage?

```sql

COLUMN SPACE_USED_GB FORMAT 999,999.99 HEADING 'SPACE USED|(GB)'
COLUMN SPACE_LIMIT_GB FORMAT 999,999.99 HEADING 'SPACE LIMIT|(GB)'
COLUMN AVAILABLE_SPACE_GB FORMAT 999,999.99 HEADING 'AVAILABLE SPACE|(GB)'
COLUMN USED_PERCENT FORMAT 999.99 HEADING 'USED|(%)'

SELECT
    ROUND(SPACE_USED/1024/1024/1024,2) AS SPACE_USED_GB,
    ROUND(SPACE_LIMIT/1024/1024/1024,2) AS SPACE_LIMIT_GB,
    ROUND((SPACE_LIMIT - SPACE_USED)/1024/1024/1024,2) AS AVAILABLE_SPACE_GB,
    ROUND((SPACE_USED/SPACE_LIMIT)*100,2) AS USED_PERCENT
FROM
    v$recovery_file_dest;

```

![IMG](assets/images/19c-pactical/archive-log/11.png)
