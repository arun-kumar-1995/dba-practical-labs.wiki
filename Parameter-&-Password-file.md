## Create pfile from spfile to location '/home/oracle/init<sid.ora
```sql

-- Craete Parameter file 
CREATE PFILE='/home/oracle/initPROD.ora' FROM SPFILE;

-- verify  
ls -rtl /home/oracle/

```
![img](assets/images/19c-pactical/1.png);

## Create password file with sys password as oracle1

```sql

-- Connect to environment 
. oranev
PROD

--Create Password file
Using `orapwd` utility we create password file

orapwd file=$ORACLE_HOME/dbs/orapwPROD password=oracle1 entries=5 force=y;
```
![img](assets/images/19c-pactical/2.png);

## Create parameterfile in different location /u01 & start the DB to up and running condition.

```sql
-- Check current parameter file
SHOW PARAMETER spfile;

-- Create Parameter file in /u01 
CREATE PFILE='/u01/initPROD.ora' FROM SPFILE;

!ls -rtl /u01/initPROD.ora


-- Shutdown Database
shutdown immediate

-- Start db using new parameter file
startup pfile='/u01/initPROD.ora';

-- verify instance and database
SHOW PARAMETER spfile;

SELECT name, open_mode FROM v$database;

```
![img](assets/images/19c-pactical/3.png);
![img](assets/images/19c-pactical/4.png);

## How to check all parameters associated with database?
To identify all parameters associated with database i will query V$PARAMETER view and Perform Select .

```sql
SELECT name, value , issys_modifiable FROM v$parameter;
```

## How to change specific parameters with Scope=both/spfile/memory?
using ALTER SYSTEM SET command 

```sql
ALTER SYSTEM SET parameter=value SCOPE=BOTH|SPFILE|MEMORY;

```
## How to check which parameter files required DB bounce for the changes to get reflected?
Parameter are classified as Static and Dynamic parameter. Static parameter required downtime and only accept scope=SPFILE.  
To identify Parameter that required DB Bounce i will query V$PARAMETER and apply filter on column ISSYS_MODIFIABLE=FALSE

```sql
SELECT name, value
FROM v$parameter WHERE ISSYS_MODIFIABLE=FALSE
ORDER BY name;
```

## How to check which parameter files which can be change dynamically ?
To identify parameter which can be change dynamically i will query V$PARAMETER having `issys_modifiable` to **Immediate** and **Deferred** can be changed dynamically. <br>

**For Example**

```sql
SELECT name, value FROM v$parameter WHERE ISYS_MODIFIABLE != 'FALSE';
```

## How to check which parameter files cannot be changed?
To identify which parameter files cannot be changed i will query v$parameter and check for ISSYS_MODIFIABLE value.<br> If it shows STATIC then these PARAMETER can't be changed and required Database downtime.

```sql
SELECT name, value FROM v$parameter WHERE ISYS_MODIFIABLE = 'FALSE';
```

