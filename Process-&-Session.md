- ## Q.  How to check total/active/inactive session?
  To identify active, inactive session i will query V$SESSION and filter on column status with ACTIVE or INACTIVE;

```sql

COL ACTIVE_SESSION   FORMAT 999 HEADING 'ACTIVE SESSION'
COL INACTIVE_SESSION FORMAT 999 HEADING 'INACTIVE SESSION'


SELECT
    COUNT(*) AS TOTAL,
    SUM(CASE WHEN STATUS='ACTIVE' THEN 1 ELSE 0 END) AS ACTIVE_SESSION,
    SUM(CASE WHEN STATUS='INACTIVE' THEN 1 ELSE 0 END) AS INACTIVE_SESSION,
FROM v$session
WHERE username IS NOT NULL;


-- Active session
SELECT
    sid, serial#, usename
FROM v$session
WHERE status='ACTIVE' AND username IS NOT NULL;

-- Inactive session
SELECT
  sid, serial#, username
FROM v$session
WHERE status 'INACTIVE' AND username IS NOT NULL;

```

![img](assets/images/19c-pactical/7.png)

- ## Q.  How to identify and kill inactive session?

To identify INACTIVE session i will query V$SESSION and apply filter on status column and will select SID and SERIAL#<br>
Once i get sid and serial# i will execute command ALTER SESSION.

```sql
-- Step 1 - Identify INACTIVE session
SELECT
    sid, serial# , username
FROM v$session
WHERE status != 'ACTIVE';

-- Step 2 - Terminate session
ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;
```

![img](assets/images/19c-pactical/5.png)

- ## Q.  How to kill multiple inactive session via script?

```sql
-- Create Script directory
mkdir /home/oracle/scripts
cd /home/oracle/scripts

vi kill_inactive_session.sh

SET HEADING OFF
SET FEEDBACK OFF

SPOOL /home/oracle/scripts/kill_session.sql

SELECT
  'ALTER SYSTEM KILL SESSION ''' || sid || ',' || serial# || ''' IMMEDIATE;'
FROM v$session
WHERE status='INACTIVE' AND username IS NOT NULL;

SPOOL OFF

@/home/oracle/scripts/kill_session.sql

SET HEADING ON
SET FEEDBACK ON

-- Execute SQL Script
sqlplus / as sysdba
@/home/oracle/scripts/kill_inactive_session.sql
```

![img](assets/images/19c-pactical/6.png)

## Q.  How do you identify blocking and blocked sessions?

```sql
COL BLOCKED_SID FORMAT 999 HEADING 'BLOCKED ID'
COL BLOCKED_USER FORMAT A20 HEADING 'BLOCKED USER'
COL BLOCKING_SID FORMAT 999 HEADING 'BLOCKING ID'
COL BLOCKING_USER FORMAT A20 HEADING 'BLOCKING USER'
COL WAIT_TIME FORMAT 9999 HEADING 'WAIT TIME(SEC)'

SELECT
  bs.sid AS BLOCKED_SID,
  bs.username AS BLOCKED_USER,
  bs.program,
  bs.sql_id AS SQL_ID,
  bl.sid  AS BLOCKING_SID,
  bl.username AS  BLOCKING_USER,
  bs.event AS EVENT,
  bs.state,
  bs.seconds_in_wait AS WAIT_TIME
FROM v$session bs
JOIN v$session bl
ON bs.blocking_session = bl.sid
WHERE bs.blocking_session IS NOT NULL;
```

![img](assets/images/19c-pactical/8.png)

## Q.  Commands to check blocking session?

To identify Blocking Session I will query v$session and apply filter on blocking session.

```sql

SELECT
 sid, serial#, username
FROM v$session
WHERE blocking_session IS NOT NULL;

```

## Q.  How to increase process parameters?

```sql
SET LINE 100
 COL PROCESS_NAME FORMAT A20;
 COL PROCESS_VALUE FORMAT A20


-- Step 1 - Identify ISYS_MODIFIABLE value
SELECT
    name AS process_name,
    value AS process_value,
    issys_modifiable AS issys_modifiable
FROM v$parameter
WHERE name = 'processes';

-- Step 2
ALTER SYSTEM SET processes=300 SCOPE=SPFILE;

-- Step 3 Restart Database
Shutdown immediate
startup

-- Check process value
SELECT
    name AS process_name,
    value AS process_value,
    issys_modifiable AS issys_modifiable
FROM v$parameter
WHERE name = 'processes';

```

![img](assets/images/19c-pactical/9.png)
![img](assets/images/19c-pactical/9-1.png)
