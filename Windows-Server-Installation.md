# Windows Server Installation

## Purpose
While a standard deployment of Windows in any version should use the VM template typically, there are cases where it's appropriate to build from the ISO/DVD for a clean install of windows.  This document is intended to describe primarily the steps that should be take to for a fresh OS install and as a record of the steps taken for the Virtual Machine Templates.

This document also includes details of the policies applied through Group Policy one joined to the domain and in the proper OU.

## Hardware
​Versions of Windows after 2003 are built with Symetrical Multi Processing (SMP) as an expectation.  The typical workload of a windows machine benefits from having 2 CPU's which most people can attest to when they log into a Windows Server and try to do just about anything.  With that said, the base Hardware provided as part of the VM Template is as follows:

*​​​​​ 2 CPU w/ 1 Socket
* 4 GB Memory
* 50 GB Hard Drive
* EFI/UEFI Bios

The 50 GB hard drive is intended for the OS only.  All applications should be installed on the secondary drive.  For components like IIS, this means a post install move script.  This is the intended standard and exception may be applicable but the vast majority of systems should stick to 50 GB for the OS and the secondary drives would accommodate the installs and data.

## Disk Partition
​Windows Partitions are fairly straight forward since we are only supplying one disk and windows doesn't natively support mount points or partitions for different parts of the Operating system like Linux does.  However, the partition scheme should look like the below:

Disk | Partition | Partition Type | Partition Size | Mount Point
---- | --------- | -------------- | -------------- | -----------
Disk 0 |
| | Partition 1 | Recovery | 450 MB | 
| | Partition 1 | System | 99 MB | 
| | Partition 1 | Reserved | 16 MB | 
| | Partition 1 | Primary | 49 GB | C:\

## Base OS Install
The base OS install generally is generic starting with Windows 2008.  Newer OS Installs generally select the disk that is available for boot and install.  In VMware, the OS disk size is defined by the Virtual Hardware and should be 50 GB.  In physical hardware, the preference is to configure the logical disk to be 50 GB.  In some cases that isn't possible so creating a 50 GB partition would be appropriate.

In addition to the Base OS Install the following Components should be added as well:

* .Net 3.5 Framework​
* .Net 4.x Framework
* SNMP Server and Utilities

These can be installed with the Server Manager GUI or Powershell.  The ISO for Windows should be mounted for this process.

**Powershell**

    Add-WindowsFeature NET-Framework-Core,Net-Framework-45-Core,SNMP-Service,RSAT-SNMP

**Server Manger**
   //picture for Server Manager

After the base OS is installed, the default Local Administrator password should be assigned and then move on to the Standard Settings.

## Physical Servers
Most of the installation of a physical server is the same as the installation on a virtual machine.  One of the consistent differences that should be addressed is networking.  For servers running Windows 2012 and newer, Microsoft included the ability to Team your network interfaces using the native OS.  While there may be times it is better to leverage the Hardware Vendors solution, those solutions require continual updates and do not provide a consistent standard across different hardware.

NIC Teaming algorithm can be selected based on the switch:

Switch Configuration | ​Server Algorithm |
-------------------- | ---------------- |
Separate Switches - No LACP or Virtual Port Channel capable | ​Switch Independent
​Separate Switches - LACP or Virtual Port Channel configured | ​LACP
​Same Switch - No LACP or Virtual Port Channel | ​Switch Independent
​Same switch - LACP | ​LACP

**PowerShell Commands**

    Get-NetAdapter
    Rename-NetAdapter -Name Ethernet -NewName (switch)-(port)
    Rename-NetAdapter -Name Ethernet1 -NewName (switch)-(port)

    New-NetLBFOTeam -Name Team -TeamMembers 'Ethernet1','Ethernet' -Force
    **Note: TeamMembers should be the names of the adapters
    
    Add-NetLBFOTeamNic -Team Team -VLANID (vlanid) -Name (IPSubnet)-(Mask​)
    New-NetIPAddress -IPAddress (ipaddress) -DefaultGateway (gateway) -PrefixLength (CIDR Net Mask) -InterfaceAlias (lbfo nic name above)

​**Method using GUI**
//screen shots needed here

When configuring the network adapter with a VLAN ID, the switch port(s) should be configured as tagged.  The Virtual Adapter is assigned the VLAN ID and uses the Physical NIC's to transport information to the network.  This creates a lot of flexibility because additional network can be quickly created on the server by simply creating a new LBFO Team Nic

## Standard Settings
After installing Windows, there are several settings that are not easily managed through GPO that should be set for the OS.  All other settings should be generally managed by GPO settings.  The settings that should be configured are:

​* NTFS permissions - C:\ Drive
* Page File Size
* Windows Updates

**NTFS Permissions**

The default for OS's on any new Drive is to include more access to the root of the C:\ Drive for users than is necessary.  The two permissions that are applied for this are CreatorOwner and Users (applied to sub folders).  This setting affords users to create folders and when the folder is created they have full permissions at the root of the C:\ Drive.

    //Picture here

**Page File Size**

Windows is set to automatically configure the Page File size for you by default.  While for a user running windows, this is sufficient, servers that don't often have interaction can easily consume large amounts of space for many reasons (including memory leaks in programs).  Generally, most applications don't gain much by having a large amount of Page File space available so we are going to set the page file size to 4GB by default and 8GB max (regardless the size of the memory on the VM).

    ​$CompSys = Get-WMIObject Win32_ComputerSystem
    $CompSys.AutomaticPageFile = $False
    $CompSys.Put()

    $pf = Get-WMIObject Win32_PageFile
    $pf.InitialSize = 4096
    $pf.MaximumSize = 8192
    $pf.put() 

​Likewise you can also make change to the page file in the System Properties as show below:

    //Picutures to change PageFile

The CreatorOwner Permission should be removed and Users should be limited to Read and Execute access at the root of C:\.  In order to do that the following should be executed.

    $Acl = Get-ACL C:\
    $Acl.RemoveAccessRule($Acl.Access | Where{$_.IdentityReference -like "*Creator*"})
    $Acl.RemoveAccessRule($Acl.Access | Where{$_.IdentityReference -like "*Users*" -and $_.FileSystemRights -notlike '*Read*'}
    $Acl | Set-ACL C:\​

​​Likewise you can also make the changes in the Windows Explorer with the following steps:

    //Pictures of steps for NTFS Permissions

​**Windows Updates​​**

It is appropriate to have a proper solution for patching at regular and needed intervals.  However, in order to ensure the best state for security and stability, we should install all of the latest updates.  This will help make sure nothing is missed.

There are several different ways of installing Windows updates for 2012 and 2016 Server OS

​* sconfig - command line tool for Windows Server Core (also works in non-core)
  - Select option 6 to Download and install the latest updates
* Control Panel for Updates
* PowerShell (must be on the server to execute the download and update part - remote does not work)

Using sconfig, the screens would look something like this:
    //Picture of sConfig

Control Panel Update follows the standard process:​

    //picture of control panel

Powershell Update is a bit more complicated.  The code would look something like this:
​    //code needed

***IMPORTANT: you may need to run updates more than once including reboots to ensure all updates are applied
During the windows updates process, binary files a tracked in the winsxs folder.  This folder grows significantly to ensure backward compatibility and the ability to uninstall.  For a standard image, we should typically not be removing updates or service packs after rolling out a new server and there is no need to consume this space.  The windows VM templates have been cleaned up with this in mind with the following commands:

    ​dism /online /cleanup-image /spsuperseded
    dism /online /cleanup-image /startcomponentcleanup /resetbase

## Standard Software
Most organization have server specific software that is needed to be installed.  As this document is intended to provide direction for having a standard image (VM Template), you will need to determine what (if any) additional software should be installed in the Template.  In many cases, the software needs to be installed after deploying the VM template.  Some examples are:

* McAfee Anti-Virus Software
* System Center Configuration Manager
* System Center Operations Manager
* And many others

**Microsoft Windows Management Framework (WMF)**
One package that is advantageous to have on Windows Servers is the latest Windows Management Framework.  The current version 5.1 allows you to install modules from a remote repository without having to download and install MSI's as well as some other quite valuable features.

[Windows 2012 R2 and Windows 8.1 x64](https://download.microsoft.com/download/6/F/5/6F5FF66C-6775-42B0-86C4-47D41F2DA187/Win8.1AndW2K12R2-KB3191564-x64.msu)

[Windows 2008 R2 and Windows 7 x64](https://download.microsoft.com/download/6/F/5/6F5FF66C-6775-42B0-86C4-47D41F2DA187/Win7AndW2K8R2-KB3191566-x64.zip)

**Note: Once These are installed, any dism cleanup could make it impossible to remove the WMF framework installed.  This could have an impact on specific applications that require older versions of WMF (like Older Exchange Versions)

## Post Deployment GPO Settings
In many cases GPO settings will have some organization specific configuration that is necessary.  However, there are a number of GPO Settings that are either good practice and or nice to have.  In conjunction to detailing below the settings and their values, the you can also grab the GPO objects as broken out in this document.