* ## How to check total/active/inactive session?
To identify active, inactive session i will query V$SESSION and filter on column status with ACTIVE or INACTIVE;

```sql
-- Active session
SELECT 
    sid, serial#, username, status
FROM v$session
WHERE status='ACTIVE';

-- Inactive session
SELECT
  sid, serial#, username
FROM v$session
WHERE status != 'ACTIVE';

```
* ## How to identify and kill inactive session?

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

* ## How to kill multiple inactive session via script?

```sql
-- Create Script directory 
!mkdir /home/oracle/scripts 
!cd /home/oracle/scripts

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

* ## Commands to check blocking session?
To identify Blocking Session I will query v$session and apply filter on blocking session.

```sql

SELECT
 sid, serial#, username
FROM v$session
WHERE blocking_session IS NOT NULL;

```

* ## How to increase process parameters?

```sql
-- Step 1 - Identify ISYS_MODIFIABLE value
SELECT 
  name, value, issys_modifiable 
FROM v$parameter 
WHERE name LIKE 'process%';

-- Step 2
ALTER SYSTEM SET processes=300 SCOPE=SPFILE;

-- Step 3 Restart Database
Shutdown immediate
startup

-- Check process value
SELECT 
 name, value 
 FROM v$parameter
 WHERE name='PROCESSESS';

```