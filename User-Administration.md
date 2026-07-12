## Q. Create a user named as SHAUSR

```sql
CREATE USER shausr IDENTIFIED BY PASSWORD
ACCOUNT UNLOCK;
```

## Q. How to check number of user and their account status at DB level?

```sql

SELECT
name
FROM v$dba_users;
```

## Q. How to lock user account?

```sql

-- Step 1.  Check Account Status

-- Step 2. Lock User account
ALTER USER arun ACCOUNT LOCK;

-- Step 3. Verify User account status
```

## Q. How to unlock User account?

```sql
-- 
ALTER USER arun ACCOUNT UNLOCK;
```

## Q. How to identify the default tablespace allocated to particular user?

## Q. How to drop a user normally and with cascade option?

## Q. How to check system privilege assinged to a user?

## Q. How to check Object privilege assinged to a user?

## Q. How to check what roles is assinged to a user?

## Q. Create a script to Kill all session of a specific user?
