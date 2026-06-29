# Pre-request

- Check OS version
```bash
cat /etc/os-release
```
- Check for Free Space
```bash
free -h
df -h
```
![img](assets/images/oracle-19c-installation/1.png)


# Oracle 19C Installation Steps
Follow below steps to install Oracle 19C on Oracle lnux.

## 1. Install Require package

```bash
yum install -y oracle-database-preinstall-19c
```
![img](assets/images/oracle-19c-installation/2.png)

## 2. Verify Installation

```bash
rpm -qa | grep oracle-database-preinstall

# Check for Required package
rpm -qa | grep gcc
rpm -qa | grep ksh
rpm -qa | grep glibc

# Check for Oracle User
id oracle


# Check for Kernel Parameters
sysctl -a

# Check for user limits
ulimit -a

# Verify Groups
getent group oinstall
getent group dba
getent group oper
```
This will install Required Packages, create Oracle user, GROUPS (oinstall, dba, oper), configure Kernel parameters, User limits.

![img](assets/images/oracle-19c-installation/3.png)

## 3. Change Oracle Password

```bash
passwd oracle

```
![img](assets/images/oracle-19c-installation/4.png)


## 4. Set Enforcing to permessive

```bash
vi /etc/selinux/config
enforcing -> Permissive
: wq
```
![img](assets/images/oracle-19c-installation/5.png)

## 5. Directory Creation and set ownership

```bash
mkdir -p /u01/app/oracle/product/19.0.0/dbhome_1
mkdir -p /u01/app/oraInventory

# Set Ownership
chown -R oracle:oinstall /u01
chmod -R 775 /u01

# Verify
ls -ltr /u01
```

![img](assets/images/oracle-19c-installation/6.png)

## 6. Copy Oracle Software to Home location

```bash
cd /media/sf_software/
cp LINUX.X64_193000_db_home.zip /u01/app/oracle/product/19.0.0/dbhome_1

# Set ownership
chown  -R oracle:oinstall  /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip
chmod  -R 775 /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip

ls -ltr /u01/app/oracle/product/19.0.0/dbhome_1/ 
# Restart Server
init 6

```
![img](assets/images/oracle-19c-installation/7.png)

## 7. Edit Bash profile for Environment set up

Once Server is restart then Switch to Oracle User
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
![img](assets/images/oracle-19c-installation/8.png)
![img](assets/images/oracle-19c-installation/9.png)

## 8. unzip Oracle Software
Switch to Oracle User and go to Oracle home location

```bash
su - oracle
cd $ORACLE_HOME
[oracle@localhost dbhome_1]$ pwd
/u01/app/oracle/product/19.0.0/dbhome_1
[oracle@localhost dbhome_1]$ unzip LINUX.X64_193000_db_home.zip 
```
![img](assets/images/oracle-19c-installation/10.png)

## 9. Oracle Software Installation

```bash
cd $ORACLE_HOME
./runInstaller -ignorePrereq -waitforcompletion -silent -responseFile ${ORACLE_HOME}/install/response/db_install.rsp   oracle.install.option=INSTALL_DB_SWONLY ORACLE_HOSTNAME=localhost.localdomain UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=/u01/app/oraInventory SELECTED_LANGUAGES=en,en_GB ORACLE_HOME=${ORACLE_HOME} ORACLE_BASE=${ORACLE_BASE} oracle.install.db.InstallEdition=EE oracle.install.db.OSDBA_GROUP=dba oracle.install.db.OSBACKUPDBA_GROUP=dba oracle.install.db.OSDGDBA_GROUP=dba     oracle.install.db.OSKMDBA_GROUP=dba oracle.install.db.OSRACDBA_GROUP=dba SECURITY_UPDATES_VIA_MYORACLESUPPORT=false DECLINE_SECURITY_UPDATES=true

```
![img](assets/images/oracle-19c-installation/11.png)

## 10. Run Script
Login as root and run two scripts.
```bash
su - root

# Run these scripts
1. /u01/app/oraInventory/orainstRoot.sh
2. /u01/app/oracle/product/19.0.0/dbhome_1/root.sh
```

![img](assets/images/oracle-19c-installation/12.png)