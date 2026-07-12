## Q. Create a user named as SHAUSR

```sql
SET LINE 100
COL USERNAME FORMAT A20
COL ACCOUNT_STATUS FORMAT A20

CREATE USER shausr IDENTIFIED BY PASSWORD
ACCOUNT UNLOCK;

-- Step 2. Verify User
SELECT user_id, username, account_status
FROM dba_users
WHERE username='SHAUSR';
```
![img](assets/images/19c-pactical/user-administration/1.png)

## Q. How to check number of user and their account status at DB level?

```sql

SELECT
    user_id,  username,  account_status, profile
FROM dba_users;
```
![img](assets/images/19c-pactical/user-administration/2.png)

## Q. How to lock user account?

```sql

-- Step 1.  Check Current Account Status
SELECT
    user_id,  username,  account_status, profile
FROM dba_users
WHERE username='SHAUSR';

-- Step 2. Lock User account
ALTER USER shausr ACCOUNT LOCK;

-- Step 3. Verify User account status after lock
SELECT
    user_id,  username,  account_status, profile
FROM dba_users WHERE username='SHAUSR';

```
![img](assets/images/19c-pactical/user-administration/3.png)
## Q. How to unlock User account?

```sql

--Step 1.  Unlock user
ALTER USER shausr ACCOUNT UNLOCK;


-- Step 2. Check Status
SELECT
    user_id,  username,  account_status, profile
FROM dba_users
WHERE username='SHAUSR';
```
![img](assets/images/19c-pactical/user-administration/4.png)

## Q. How to identify the default tablespace allocated to particular user?

```sql
SELECT
    user_id,  username, default_tablespace
FROM dba_users
WHERE username='SHAUSR';
```

![img](assets/images/19c-pactical/user-administration/5.png)

## Q. How to drop a user normally and with cascade option?

```sql
-- This will drop only user
DROP USER arun;

-- This will delete user and all its metadata
DROP USER arun CASCADE;
```

## Q. How to check system privilege assinged to a user?

```sql
COL GRANTEE      FORMAT A20
COL PRIVILEGE    FORMAT A20
COL ADMIN_OPTION FORMAT A20 HEADING 'ADMIN OPTION'

SELECT
grantee, privilege, admin_option AS ADMIN_OPTION
FROM dba_sys_privs
WHERE grantee='SHAUSR';
```
![img](assets/images/19c-pactical/user-administration/6.png)

## Q. How to check Object privilege assinged to a user?

```sql
COL GRANTEE      FORMAT A20
COL GRANTOR      FORMAT A20
COL PRIVILEGE    FORMAT A20
COL TABLE_NAME FORMAT A20 HEADING 'TABLE NAME'

SELECT
    grantee, privilege, table_name grantor 
FROM dba_tab_privs
WHERE grantor='SHAUSR';
```
![img](assets/images/19c-pactical/user-administration/7.png)

## Q. How to check what roles is assinged to a user?

```sql
COL GRANTEE       FORMAT A20
COL ADMIN_OPTION  FORMAT A20 HEADING 'ADMIN OPTION'
COL GRANTED_ROLE  FORMAT A20 HEADING 'GRANTED ROLE'
SELECT
    grantee, granted_role,admin_option
FROM dba_role_privs
WHERE grantee = 'SHAUSR';

```

![img](assets/images/19c-pactical/user-administration/8.png)
