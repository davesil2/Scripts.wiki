# Linux Server Installation

## Purpose
While a standard deployment of Linux (RedHat or CentOS) in any version should use the VM template typically, there are cases where it's appropriate to build from the ISO/DVD for a clean install of Linux.  This document is intended to describe primarily the steps that should be take to for a fresh OS install and as a record of the steps taken for the Virtual Machine Templates.​

## Hardware
Modern OS's benefit from multiple thread execution so the default configuration for a server OS should generally be configured with 2 vCPU's and one sock​et.

Additionally, when hot adding CPU's only sockets can be added so the CPU count would always increase by 2.

* 2 vCPU w/ 1 socket
* 4 GB Memory
* 50 GB - OS disk
* EFI/UEFI

The 50 GB disk for the operating system is intended to be only for the Operating System.  Although the partition scheme (next section) leave a chunk of free space, it is intended that Applications and Data be stored on a separate disk using LVM for partitioning and device access.​​  This model is sufficient for most use cases.

## Disk Partition
The disk partition scheme is important because when the root OS fills up, it goes into a safe mode and no more writes can occur.  Typically space is consumed in /var and /home and /tmp is often used improperly so it is a security risk.

Device | Partition | Logical Name | Size | Mount Path
------ | --------- | ------------ | ---- | ----------
/sda | | | 50 GB | 
| | /sda1 | | 500 MB | /boot
| | /sda2 | os | | |
| | | root | 10 GB | /
| | | var | 10 GB | /var
| | | home | 4 GB | /home
| | | tmp | 4 GB | /tmp
| | | swap | 4 GB | swap

fstab reconfiguration: configure /tmp with noexec,nosuid,nodev

Device Path | Mount Path | File System | Options | FS Freq | FS Pass #
----------- | ---------- | ----------- | ------- | ------- | ---------
/dev/mapper/os-root | / | xfs | defaults | 0 | 0
UUID=(system specific) | /boot | xfs | defaults | 0 | 0
UUID=(system specific) | /boot/efi | vfat | umask=0077,shortname=winnt | 0 | 0
/dev/mapper/os-home | /home | xfs | defaults | 0 | 0
/dev/mapper/os-tmp | /tmp | xfs | defaults,nosuid,noexec,nodev | 0 | 0
/dev/mapper/os-var | /var | xfs | defaults | 0 | 0
/dev/mapper/os-swap | swap | swap | defaults | 0 | 0

## Install Base OS
During a base os install in minimal config, there are only a hand full of options you can select.  Basically using the LVM configuration, setting root password, basic network config and enable NTP on the system is sufficient.
 
    Specify root user password
    Enable timeZone and ntp

## Physical Systems
Most of the physical systems configuration should be reflect the same as a Virtual machine.

## Install Common Packages
After a minimal install of CentOS, there are very few packages available to be used.  Below are the starting packages needed for typically system usage.

    yum install nano bind-utils openssh-clients lsof zip unzip cifs-utils nfs-utils pciutils wget sg3_utils ntp epel-release mlocate perl yum-utils yum-cron yum-plugin-security open-vm-tools​ net-snmp

Package Name | Package Description
------------ | -------------------
nano | cli text editor with ctrl based shortcuts
bind-utils | DNS Utilities
openssh-clients | tools for utilizing SSH
lsof | List Open Files
zip | zipping utility
unzip | unzipping utility
cifs-utils | CIFS and SMB utilities (mounting windows shares)
nfs-utils | NFS utilities (mounting NFS shares)
pciutils | Tools for managing PCI info
wget | cli tool for retrieving http data
sg3_utils | SCSI utilities (rescan-scsi-bus.sh)
ntp | Time Services
mlocate | local file system indexing tool (locate)
perl | Command Line Scripting Language
yum-utils | Utilities needed for yum
yum-cron | Utility to manage yum repo
yum-plugin-security | utility to see and install security updates
open-vm-tools | vmware integartion for the kernel
net-snmp | SNMP Server

**Note: for RedHat Systems, you will have to register the OS with RedHat Subscription Manager to allow update and package installs.

    subscription-manager register
    **Follow Prompts using your RedHat Subscription email and password
    
    subscription-manager attach

## Disable Firewall:
The firewall can prevent services access.  By default, firewalling is handled by the firewall appliances.
​
    systemctl disable firewalld
    systemctl stop firewalld

## Configure Base sudoers file
SSH is configured to not allow login as root remotely.  When logging in, you will either need to use sudo to execute commands/change user or you will need to know the root password.

Sudo is a powerful tool to allow visibility to who is doing what and control who is allowed to do what through the suoders file.  The below is configured to allow general Linux Admins the ability to execute all commands as any user including root.

    echo -e "%Linux^Admins\t\t\t\tALL=(ALL)\t\tNOPASSWD:ALL" > /etc/sudoers.d/zAdmins
    chmod 440 /etc/sudoers.d/zAdmins

**Note: This assumes the general Admins group for Linux systems is "Linux Admins" in AD
**Note: zAdmins is used to ensure this sudoers is evaluated last

## Disable SELinux
SELinux is for security purposes to help prevent code execution that isn't valid or trusted.  Most systems do not require this level of security and causes a lot of trouble with running typical processes so turning it off is preferable.
 
    sed -i 's/=enforcing/=permissive/g' /etc/selinux/config
 
**Note: the above command only changes the persistent config, you will need to reboot or use setenforce to change the running environment selinux mode

## Log Rotation Compression
Logs often take up a lot of unnecessary space.  While having the log data is very helpful for troubleshooting, it's only needed occasionally.  The below configures compression of log files to .gz files after they are not being written to
 
    sed -i 's/#compress/compress/g' /etc/logrotate.conf

**Note:  there are tools like zcat, zless, zgrep that can search these files without uncompressing them

## Configure SSH
The default configuration of SSH is often distro specific but since the default server key size is 1024, we want to increase that as well as ensure that root is not able to login.

    sed -i 's/#PermitRootLogin yes/#PermitRootLogin no/g' /etc/ssh/sshd_config
    sed -i '/#ListenAddress ::/a AllowGroups linux^admins' /etc/ssh/sshd_config
 
**Note: Since PermitRootLogin is commented out with the hash (#), it is techically not allowed but just to make it a little harder than uncommenting a line, we are also changing the value

## Configure NTP
The NTP configuration is intended specifically to pull the ntp time rather than to provide NTP services.  The configuration below ensures that NTP is pulling it's time from the domain controllers.
 
    sed -i '/iburst/d' /etc/ntp.conf
    sed -i '/# Please/a server (ntp server here)' /etc/ntp.conf
    sed -i '/# Please/a server (ntp server here)' /etc/ntp.conf

**Note: replace "(ntp server here)" with appropriate NTP server dns or ip address.  You can add additional after if necessary

## Microsoft Packages
With Microsoft starting to release components for Linux and the proliferation of PowerShell Core being GA, the standard build now includes the Microsoft repo and installing powershell tools.

    #Install Repo
    curl https://packages.microsoft.com/config/rhel/7/prod.repo > /etc/yum.repos.d/microsoft.repo

    #Install PowerShell and OMI Server​
    yum install powershell omi-psrp-server krb5-workstation​ -y

**Note: OMI Server allows for PowerShell Remoting on Linux Systems

## Configure SNMP Service
The primary method for monitoring Linux Servers is using snmp.  The package should already be installed but the service needs to be enabled and configure the community strings.

    #Move config file to .bak​
    mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.bak

    #Add configuration settings​
    echo "rocommunity (read only community string)" >> /etc/snmp/snmpd.conf
    echo "syslocation (location)" >> /etc/snmp/snmpd.conf
    echo "syscontact (contact email)" >> /etc/snmp/snmpd.conf​

**Note: replace the sections with () with appropriate values

## Setup PBIS (Power Broker Identity Services)
There are a number of ways to join a Linux Machine to a windows domain.  Among them are software like winbind, sssd which are "native" to most repo's.  One of the struggles with these is that they have a number of dependencies and sometimes don't work right away.
 
PBIS is a commercial package that offers a free edition that is sufficient for joining the domain and performing most functions.
 
    #Install Repo
    ​wget http://repo.pbis.beyondtrust.com/yum/pbiso.repo ​​​-O /etc/yum.repos.d/pbiso.repo
    yum install pbis-open -y
    
    #Configure Defaults
    /opt/pbis/bin/config AssumeDefaultDomain true
    /opt/pbis/bin/config LoginShellTemplate "/bin/bash"
    /opt/pbis/bin/config HomeDirTemplate %H/%D/%U

## Configure Nano for Color
Some system editors automatically enable color editing.  Nano by default has the color definition but is not turned on by default.  Additionally, the nano editor is a great editor to use as default.

    ​sed -i 's/# include/include/g' /etc/nanorc​
    echo "export EDITOR=nano" >> /etc/profile​

## Configure Connection keep alive
Firewalls keep track of sessions liveliness to keep memory and processing down to reasonable numbers.  Many systems don't keep valid track of their sessions though or keep them going if there is not activity.  When this occurs, firewalls end those sessions (often 20 min session time out limits).  While this can be adjusted on firewalls, they don't always have the horse power to put the session time out at the needed valued.  Often, the application requires no timeout which means that the session will live until the firewall is rebooted (wasting resources).
 
The below options set the network stack to keep track of session activity and liveliness.  The default values are set quite high for the initial keep alive time (default of 7200 sec  or 2 hours).  Setting to 600 sec allows the keep alive to be well within that default value on firewalls.
 
    echo "net.ipv4.tcp_keepalive_time = 600" >> /etc/sysctl.conf
    echo "net.ipv4.tcp_keepalive_intvl = 60" >> /etc/sysctl.conf
    echo "net.ipv4.tcp_keepalive_probes = 20" >> /etc/sysctl.conf

## Configure Default Cron Jobs
Cron is the local task scheduler for most linux systems.  There are two jobs we want to ensure are on the server.
 
1.) Update local files index
2.) Update DNS
 
    echo "$(echo '#################################################')" | crontab -
    echo "$(crontab -l; echo -e '## System scheduled tasks')" | crontab -
    echo "$(crontab -l; echo -e '* */4 * * *\tupdatedb > /dev/null')" | crontab -
    echo "$(crontab -l; echo -e '* * */2 * *\t/opt/pbis/bin/update-dns > /dev/null')" | crontab -
    echo "$(crontab -l; echo -e '\n\n#################################################')" | crontab -
    echo "$(crontab -l; echo -e '## Non-System Scheduled Tasks\n')" | crontab -

## Conclusion
​As the above steps are steps taken when building the VM Template for Both RedHat and CentOS, the Template image is going to provide a quicker turn around to deploying a new server vs executing all of the above steps.