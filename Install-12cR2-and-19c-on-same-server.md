In this ACTIVITY i will be configure 19C and 12R2 Oracle binaries on Same linux server.  Below are the Server and Installation Configuration.

#### Server and Installation Configuration
```bash
OS = Oracle Linux
RAM = 8GB
Proces = 2vCPU

Oracle 12cR2 in /u01
Oracle Home: /u01/app/oracle/product/12.2.0/dbhome_1

Oracle 19c in /u02
Oracle Home: /u02/app/oracle/product/19.0.0/dbhome_1
```
#### Note

Here we keep **same Oracle user (`oracle`)** and **same inventory**, but **different ORACLE_BASE / ORACLE_HOME paths** for  different Oracle Binaries

## High Level Steps

1. Create required users/groups
2. Create directory structure
3. Install OS prerequisites
4. Configure kernel parameters and limits
5. Set Permissive
6. Copy Oracle to their home location
7. Oracle user `.bash_profile`
8. Install Oracle 19c in `/u02`
9. Install Oracle 12CR2 in `/u01`
10. Create database with own name

#### Step 1 :  Create Oracle groups and user

Login as Root User
```bash
groupadd -g 54321 oinstall
groupadd -g 54322 dba
groupadd -g 54323 oper

# Oracle User
useradd -u 54321 -g oinstall -G dba,oper oracle
passwd oracle

```

#### Step 2 :  Create directory structure
```bash
# Inventory
mkdir -p /u01/app/oraInventory

# 12cR2
ORACLE_BASE=/u01/app/oracle
ORACLE_HOME=/u01/app/oracle/product/12.2.0.1/dbhome_1
mkdir -p /u01/app/oracle/product/12.2.0.1/dbhome_1

# 19c
ORACLE_BASE=/u02/app/oracle
ORACLE_HOME=/u02/app/oracle/product/19.3.0/dbhome_1
mkdir -p /u02/app/oracle/product/19.3.0/dbhome_1

# Set Ownership
chown -R oracle:oinstall /u01 /u02
chmod -R 775 /u01 /u02
```
![img](assets/images/12R2-19c-Oracle-software/1.png)

#### Step 3 : Install OS prerequisites
```bash
yum install -y \
bc \
binutils \
compat-libcap1 \
compat-libstdc++-33 \
elfutils-libelf \
elfutils-libelf-devel \
fontconfig-devel \
gcc \
gcc-c++ \
glibc \
glibc-devel \
ksh \
libaio \
libaio-devel \
libgcc \
libstdc++ \
libstdc++-devel \
libX11 \
libXau \
libXi \
libXtst \
libXrender \
libXrender-devel \
libxcb \
make \
policycoreutils \
policycoreutils-python \
smartmontools \
sysstat \
unixODBC \
unixODBC-devel
```
![img](assets/images/12R2-19c-Oracle-software/2.png)

#### Step 4: Configure kernel parameters and limits
Kernel Parameters : `vi /etc/sysctl.conf`

```bash
fs.file-max = 6815744
kernel.sem = 250 32000 100 128
kernel.shmmni = 4096
kernel.shmall = 1073741824
kernel.shmmax = 4398046511104
net.core.rmem_default = 262144
net.core.rmem_max = 4194304
net.core.wmem_default = 262144
net.core.wmem_max = 1048576

# Verify
sysctl -p
```
Limit : `vi /etc/security/limits.conf`

```bash
oracle soft nofile 1024
oracle hard nofile 65536
oracle soft nproc 16384
oracle hard nproc 16384
oracle soft stack 10240
oracle hard stack 32768

# Verify
ulimit -a 
```
![img](assets/images/12R2-19c-Oracle-software/3.png)

#### Step 5 : Set Permissive
Set Enforcing to permissive 
```bash
vi /etc/selinux/config : Set this to permissive

:wq  # Save and exit
```
![img](assets/images/12R2-19c-Oracle-software/4.png)

#### Step 6 : Copy Oracle to their home location
After copy and change ownership restart server
```bash
cd /media/sf_software
# For 12cR2 Oracle Binaries
cp linuxx64_12201_database.zip /u01/app/oracle/product/12.2.0/dbhome_1/

# For 19C Oracle Binaries
cp LINUX.X64_193000_db_home.zip /u01/app/oracle/product/19.0.0/dbhome_1

chown -R oracle:oinstall  /u01/app/oracle/product/12.2.0/dbhome_1/linuxx64_12201_database.zip

chown -R oracle:oinstall /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip

chmod -R 775 /u01/app/oracle/product/12.2.0/dbhome_1/linuxx64_12201_database.zip

chmod -R 775 /u01/app/oracle/product/19.0.0/dbhome_1/LINUX.X64_193000_db_home.zip
```
![img](assets/images/12R2-19c-Oracle-software/5.png)

#### Step 7: Bash Profile
Switch to Oracle User
```bash
# Create Bash profile
cp .bash_profile .bash_profile_19c

# Verify
ls -la /home/oracle | grep bash_profile

vi .bash_profile_19c
export TMP=/tmp
export TMPDIR=$TMP
export ORACLE_HOSTNAME=localhost.localdomain
export ORACLE_BASE=/u02/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.0.0/dbhome_1
export ORA_INVENTORY=/u01/app/oraInventory
export PATH=$ORACLE_HOME/bin:$PATH

vi .bash_profile_12cR2
export TMP=/tmp
export TMPDIR=$TMP
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/12.2.0/dbhome_1
export PATH=$ORACLE_HOME/bin:$PATH
export ORA_INVENTORY=/u01/app/oraInventory
export ORACLE_HOSTNAME=localhost.localdomain

. /home/oracle/.bash_profile_19c

```
![img](assets/images/12R2-19c-Oracle-software/6.png)
![img](assets/images/12R2-19c-Oracle-software/7.png)

#### Step 8 : Install Oracle 19C in /u02
Login as Oracle user and Switch  to 19c Oracle Home and Unzip Oracle Software

```bash
cd /u01/app/oracle/product/19.0.0/dbhome_1
unzip /software/LINUX.X64_193000_db_home.zip

# Run installer
./runInstaller -ignorePrereq -waitforcompletion -silent -responseFile ${ORACLE_HOME}/install/response/db_install.rsp   oracle.install.option=INSTALL_DB_SWONLY ORACLE_HOSTNAME=${ORACLE_HOSTNAME} UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=${ORA_INVENTORY} SELECTED_LANGUAGES=en,en_GB ORACLE_HOME=${ORACLE_HOME} ORACLE_BASE=${ORACLE_BASE} oracle.install.db.InstallEdition=EE oracle.install.db.OSDBA_GROUP=dba oracle.install.db.OSBACKUPDBA_GROUP=dba oracle.install.db.OSDGDBA_GROUP=dba     oracle.install.db.OSKMDBA_GROUP=dba oracle.install.db.OSRACDBA_GROUP=dba SECURITY_UPDATES_VIA_MYORACLESUPPORT=false DECLINE_SECURITY_UPDATES=true
# Run root scripts
su - root

# Inventory root script
/u01/app/oraInventory/orainstRoot.sh

# Oracle Home root script
/u02/app/oracle/product/12.2.0/dbhome_1/root.sh
```

![img](assets/images/12R2-19c-Oracle-software/8.png)
![img](assets/images/12R2-19c-Oracle-software/9.png)
![img](assets/images/12R2-19c-Oracle-software/10.png)

#### #### Step 9 Install Oracle 12CR2 in `/u01`
Login as Oracle user and Switch  to 12CR2 Oracle Home  and then Unzip Oracle Software

```bash
cd /u01/app/oracle/product/12.2.0/dbhome_1
unzip /software/LINUX.X64_193000_db_home.zip

# Run installer

./runInstaller -ignorePrereq -waitforcompletion -silent -responseFile ${ORACLE_HOME}/database/response/db_install.rsp   oracle.install.option=INSTALL_DB_SWONLY ORACLE_HOSTNAME=${ORACLE_HOSTNAME} UNIX_GROUP_NAME=oinstall INVENTORY_LOCATION=${ORA_INVENTORY} SELECTED_LANGUAGES=en,en_GB ORACLE_HOME=${ORACLE_HOME} ORACLE_BASE=${ORACLE_BASE} oracle.install.db.InstallEdition=EE oracle.install.db.OSDBA_GROUP=dba oracle.install.db.OSBACKUPDBA_GROUP=dba oracle.install.db.OSDGDBA_GROUP=dba     oracle.install.db.OSKMDBA_GROUP=dba oracle.install.db.OSRACDBA_GROUP=dba SECURITY_UPDATES_VIA_MYORACLESUPPORT=false DECLINE_SECURITY_UPDATES=true

# Run root scripts
su - root
# Inventory root script
/u01/app/oraInventory/orainstRoot.sh

# Oracle Home root script
/u01/app/oracle/product/12.2.0/dbhome_1/root.sh

```

![img](assets/images/12R2-19c-Oracle-software/11.png)
![img](assets/images/12R2-19c-Oracle-software/12.png)

#### Step 10 : Create database using dbca

```bash
# Directory and ownership
mkdir -p /u03
chmod -R 775 /u03
chown -R oracle:oinstall /u03

# Switch to oracle home
cd $ORACLE_HOME
cd bin

# Run DBCA
./dbca
```
![img](assets/images/12R2-19c-Oracle-software/13.png)
![img](assets/images/12R2-19c-Oracle-software/14.png)



