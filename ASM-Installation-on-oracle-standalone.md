# Pre-requisites
- Oracle Linux 7/8 installed
  ```bash
  cat /etc/os-release
  ```
- Install Oracle 19C as Pre-request
  ```bash
  yum install -y oracle-database-preinstall-19c
  ```
![img](assets/images/asm-installation-standalone/1.png)

# ASM Installation Steps On Standalone
Follow below steps for ASM installation on Oracle standalone.

## 1. Install Required ASM Packages
Login as Root user and install required packages.
```bash
# Install Oracle ASM userspace utilities
yum install -y oracleasm*

# Install Oracle ASM kernel module
yum install -y kmod-oracleasm*
```
These packages install oracle ASM library and utility required for managing ASM Disks.
- oracleasm package provides ASM utilities
- kmod-oracleasm installs all kernel drivers helps OS to identify Disks.

![img](assets/images/asm-installation-standalone/2.png)
![img](assets/images/asm-installation-standalone/3.png)

## 2. Add OS Groups

```bash
groupadd -g 54327 asmdba
groupadd -g 54328 asmoper
groupadd -g 54329 asmadmin
```

These groups provide different levels of ASM administration privileges.

- asmadmin - Holds full control on ASM and can perform full ASM Administration operation
- asmdba - Allows Database User to Access ASM disks for database files.
- asmoper - monitoring the ASM instance and perform start/stop


## 3. Add asmdba group to oracle user

```bash
# Add asmdba to oracle user
usermod -a -G asmdba oracle

# Verify
id oracle
```
We add the oracle user to the asmdba group to allow the database instance to communicate with the ASM instance and access ASM disk groups.

![img](assets/images/asm-installation-standalone/5.png)
## 4. Create Grid User

```bash
useradd -u 54331 -g oinstall -G dba,asmdba,asmoper,asmadmin,racdba grid

# Verify Grid user 
id grid
```
Grid user owns and manages Oracle Grid Infrastructure and the ASM instance.

## 5. Change Password for Grid and Oracle User

```bash
passwd oracle
passwd grid

```
![img](assets/images/asm-installation-standalone/5-1.png)

## 6.  Directory for Oracle Grid Installation

```bash
mkdir -p /u01/app/grid/product/19.0.0/grid_home

# Set ownership
chown -R grid:oinstall /u01

# Set permissions
chmod -R 775 /u01

mkdir -p /u01/app/oraInventory
chown -R grid:oinstall /u01/app/oraInventory
chmod -R 775 /u01/app/oraInventory

```
These directories store Grid Infrastructure software.<br>
Since Installation order is FROM **Grid -> Database**, So I define oraInventory owner to be **GRID.** 

![img](assets/images/asm-installation-standalone/6.png)
![img](assets/images/asm-installation-standalone/6-1.png)

## 7.  Configure Oracle ASM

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
![img](assets/images/asm-installation-standalone/7.png)

## 8.  Initialize Oracle ASM
```bash
oracleasm init

# Oracleasm status
oracleasm status
```
oracleasm init loads the Oracle ASM driver and create mountpoint  → /dev/oracleasm

Note
- oracleasm init must be executed before ASM disks can be created or scanned.

![img](assets/images/asm-installation-standalone/7-1.png)

## 9.  Adding Disks
On VM Machine add 20GB Disk and perform Disk Partition to achieve TWO Disk.

```bash
fdisk /dev/sdb
```
![img](assets/images/asm-installation-standalone/8.png)

Once Partiton is done We Disk 

```bash
oracleasm createdisk DATA /dev/sdb1
oracleasm createdisk FRA /dev/sdb2

# After creating Disk must scan
oracleasm scandisks

```


#### To check ASM Disks
```bash
oracleasm listdisks

ls -ltr /dev/oracleasm/*
```
![img](assets/images/asm-installation-standalone/9.png)

## 10. Install Grid Software

###  1. Copy Grid Software to Grid Location.
You must install compatible Grid for Oracle 19c which is **GRID 19C.**<br>
Move/Copy Grid Software to GRID HOME Location at OS Level.

```bash
cd /media/sf_doftware
cp LINUX.X64_193000_grid_home.zip  /u02/app/grid/19.0.0/grid_home/

# Set ownership
chown -R grid:oinstall /u02/app/grid/19.0.0/LINUX.X64_193000_grid_home.zip

chmod -R 775 /u02/app/grid/19.0.0/LINUX.X64_193000_grid_home.zip
```
![img](assets/images/asm-installation-standalone/10.png)

### 2. Edit Bash Profile for Grid Environment
Switch to grid user.
```bash
su - grid
ls -la | grep bash

# Copy Bash Profile
cp .bash_profile .bash_profile_grid

# Content for Bash Profile
vi .bash_profile_grid
export ORACLE_TERM=xterm
export ORACLE_SID=+ASM
export ORACLE_BASE=/u01/app/grid
export ORACLE_HOME=/u01/app/grid/product/19.0.0/grid_home
export JAVA_HOME=/usr/bin/java
export TNS_ADMIN=$ORACLE_HOME/network/admin
export LD_LIBRARY_PATH=$ORACLE_HOME/lib:/lib:/usr/lib

PATH=.:${JAVA_HOME}/bin:${PATH}:$HOME/bin:$ORACLE_HOME/bin
PATH=${PATH}:

export PATH

# Run Grid bash profile
. /home/grid/.bash_profile

# Check for environment
env | grep ORA
echo  $ORACLE_HOME;
```
![img](assets/images/asm-installation-standalone/11.png)
![img](assets/images/asm-installation-standalone/12.png)

### 3. Unzip Grid Software

Switch to grid user and go Grid home location and run below commands

```bash
cd $ORACLE_HOME;
unzip LINUX.X64_193000_grid_home.zip
```
![img](assets/images/asm-installation-standalone/13.png)
![img](assets/images/asm-installation-standalone/13-1.png)

###  4. Grid Installation Steps

```bash
cd $ORACLE_HOME;
ls -ltr .gridSetup.sh

# Run
./gridSetup.sh

```
Must run this script During pre-checks `/tmp/GridSetupActions2026-06-29_05-37-27PM/CVU_19.0.0.0.0_grid/runfixup.sh`

![img](assets/images/asm-installation-standalone/s1.png);
![img](assets/images/asm-installation-standalone/s3.png);
![img](assets/images/asm-installation-standalone/s4.png);
![img](assets/images/asm-installation-standalone/s5.png);
![img](assets/images/asm-installation-standalone/s6.png);
![img](assets/images/asm-installation-standalone/s7.png);
![img](assets/images/asm-installation-standalone/s8.png);
![img](assets/images/asm-installation-standalone/s9.png);
![img](assets/images/asm-installation-standalone/s10.png);
![img](assets/images/asm-installation-standalone/s11.png);

## 11. Create DISK Group 

Switch to Grid Home Location. Using  ASM configuration assistant (ASMCA), we create disk group where disk will stay.

```bash
cd $ORACLE_HOME/bin;
./asmca
```
![img](assets/images/asm-installation-standalone/asm1.png)
![img](assets/images/asm-installation-standalone/asm2.png)
![img](assets/images/asm-installation-standalone/asm3.png)
![img](assets/images/asm-installation-standalone/asm4.png)

## 12. ASM Verification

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

```
![img](assets/images/asm-installation-standalone/v1.png)
![img](assets/images/asm-installation-standalone/v2.png)
![img](assets/images/asm-installation-standalone/v3.png)
