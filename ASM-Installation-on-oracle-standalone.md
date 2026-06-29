## Pre-requisites
- Oracle Linux 7/8 installed
  ```bash
  cat /etc/os-release
  ```
- Oracle 19C Installed
  ```bash
  sqlplus -v
  ```

## ASM Installation Steps On Standalone


### Install Required ASM Packages

```bash
# Install Oracle ASM userspace utilities
yum -y install oracleasm*

# Install Oracle ASM kernel module
yum -y install kmod-oracleasm*

# Verify Installation
yum list available | grep oracleasm
```
These packages install oracle ASM library and utility required for managing ASM Disks.
- oracleasm package provides ASM utilities
- kmod-oracleasm installs all kernel drivers helps OS to identify Disks.

### Add OS Groups

```bash
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
```

These groups provide different levels of ASM administration privileges.

- asmadmin - Holds full control on ASM and can perform full ASM Administration operation
- asmdba - Allows Database User to Access ASM disks for database files.
- asmoper - monitoring the ASM instance and perform start/stop


### Add asmdba group to oracle user

```bash
usermod -a -G asmdba oracle
```
We add the oracle user to the asmdba group to allow the database instance to communicate with the ASM instance and access ASM disk groups.

### Create Grid User


```bash
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

# Verify Grid user 
id grid
```
Grid user owns and manages Oracle Grid Infrastructure and the ASM instance.

### Change Password for Grid User

```bash
passwd grid

```

### Directory for Grid Installation

```bash
mkdir -p /u02/app/grid/19.0.0/grid_home

# Set ownership
chown -R grid:oinstall /u02

# Set permissions
chmod -R 775 /u02
```
These directories store Grid Infrastructure software and Oracle Inventory.

### Configure Oracle ASM

Here user will be **grid** and group will be **oinstall**
Configuring ASM will automatically start and scan disks.

```bash
oracleasm configure -i

[root@localhost ~]# oracleasm configure -i
Configuring the Oracle ASM library driver.

This will configure the on-boot properties of the Oracle ASM library
driver.  The following questions will determine whether the driver is
loaded on boot and what permissions it will have.  The current values
will be shown in brackets ('[]').  Hitting <ENTER> without typing an
answer will keep that current value.  Ctrl-C will abort.

Default user to own the driver interface []: grid
Default group to own the driver interface []: oinstall
Start Oracle ASM library driver on boot (y/n) [n]: 
Scan for Oracle ASM disks on boot (y/n) [y]: 
Writing Oracle ASM library driver configuration: done
```

### Initialize Oracle ASM
```bash
oracleasm int

# Oracleasm status
oracleasm status
```
oracleasm init loads the Oracle ASM driver and create mountpoint  → /dev/oracleasm

Note
- oracleasm init must be executed before ASM disks can be created or scanned.


### Adding Disks
On VM Machine add 20GB Disk and perform Disk Partition to achieve TWO Disk.

```bash
fdisk /dev/sdb

```
Once Partiton is done We Disk 

```bash
oracleasm createdisk DATA /dev/sdb1
oracleasm createdisk FRA /dev/sdb2

# After creating Disk must scan
oracleasm scandisk

# List disk
oracleasm listdisks
```

#### To check ASM Disks
```bash
oracleasm listdisks

ls -ltr /dev/oracleasm/*
```

### Install Grid Software

### 1. Copy Grid Software to Grid Location.
You must install compatible Grid for Oracle 19c which is **GRID 19C.**<br>
Move/Copy Grid Software to GRID HOME Location at OS Level.

```bash
cp /media/sf_Software/LINUX.X64_193000_grid_home.zip /u02/app/grid/19.0.0/
chown grid:oinstall /u02/app/grid/19.0.0/LINUX.X64_193000_grid_home.zip

```

#### 2. Edit Bash Profile for Grid Environment
Switch to grid user
```bash
su - grid
ls -ltra 

# Copy Bash Profile
cp .bash_profile .bash_profile_grid

# Content for Bash Profile
vi .bash_profile_grid

export ORACLE_SID=+ASM;
export ORACLE_BASE=/u02/app/grid
export ORACLE_HOME=/u02/app/product/grid/19.0.0/grid_home

export JAVA_HOME=/usr/bin/java
export TNS_ADMIN=$ORACLE_HOME/network/admin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib

PATH=.:${JAVA_HOME}/bin:${PATH}:$HOME/bin:$ORACLE_HOME/bin
PATH=${PATH}:

export PATH

# Run Grid bash profile
. /home/grid/.bash_profile_grid

# Check for environment
env | grep ORA
echo  $ORACLE_HOME;
```

#### 3. Unzip Grid Software

Switch to Grid home location and run below commands

```bash
su - grig
cd $ORACLE_HOME;
unzip LINUX.X64_193000_grid_home.zip
```
### 4. Grid Installation Steps

```bash
cd $ORACLE_HOME;
ls -ltr .gridSetup.sh

# Run
./gridSetup.sh
```


### Create DISK Group 

Switch to Grid Home Location. Using  ASM configuration assistant (ASMCA), we create disk group where disk will stay.

```bash
cd $ORACLE_HOME;
pwd
whoami

./asmca
```

### ASM Verification

```bash
# Check for ASM Up and running
ps -ef | grep pmon

# Login to asm
. oraenv
+ASM
sqlplus / as sysasm

# Check for ASM Instance
SELECT instance_name, status FROM v$instance;

# Check No of disk groups
SELECT name, state, type, total_mb, free_mb 
FROM v$asm_diskgroup;

# Using asmcmd
asmcmd> lsdg


