
## Pre-request

- Check OS version
```bash
cat /etc/os-release
```
- Check for Free Space
```bash
free -h
df -h
```

### Install Require package

```bash
yum install -y oracle-database-preinstall-19c
```

###  Verify Installation

```bash
rpm -qa | grep oracle-database-preinstall

# Check for Oracle User
id oracle

# Check for Required package
rpm -qa | grep gcc
rpm -qa | grep ksh
rpm -qa | grep glibc

# Check for Kernel Parameters
sysctl -a

# Check for user limits
ulimit -a

# Verify Groups
getent passwd oracle
getent group oinstall
getent group dba
```
This will install Required Packages, create GROUPS (oracle, dba, oinstall), configure Kernel parameters, User limits.

### Add OPER Group

```bash

# Check for OPER Group
grep oper /etc/group

# Check if OPER is added to Oracle
id oracle

# Add OPER Group
groupadd oper

# Assign OPER group to Oracle 
usermod -aG oper oracle

# Verify
id oracle

```

### Change Oracle Password

```bash
passwd oracle

```


### Directory Creation and set ownership

```bash
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
mkdir -p /u01/app/oraInventory

# Set Ownership
chown -R oracle:oinstall /u01
chmod -R 775 /u01
```

### Edit Bash profile for Environment set up

```bash
cp .bash_profile .bash_profile_oracle
ls -la | grep bash

# Edit Bash profile and put content
vi .bash_profile_oracle

export TMP=/tmp
export TMPDIR=$TMP

export ORACLE_SID=PROD
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.0.0/dbhome_1
export LD_LIBRARY_PATH=$ORACLE_HOME/lib

export PATH=$PATH:$ORACLE_HOME/bin

# Run bash profile
. /home/oracle/.bash_profile_oracle

# Verify environments
env | grep ORA

```

## Copy Oracle Software to Home location

```bash

cp /media/sf_software/LINUX.X64_193000_db_home.zip /u01/app/oracle/product/19.0.0/dbhome_1
# Set ownership
chown  -R oracle:oinstall  /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip
chmod  -R 775 /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip

# Vrrify
ls -ltr $ORACLE_HOME;

```

## unzip Oracle Software
Switch to Oracle User and go to Oracle home location

```bash
su - oracle

cd $ORACLE_HOME;
pwd
whoami

unzip 
```

### Oracle Software Installation

```bash
cd $ORACLE_HOME
./runInstaller

```



