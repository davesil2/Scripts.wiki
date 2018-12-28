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

The CreatorOwner Permission should be removed and Users should be limited to Read and Execute access at the root of C:\.  In order to do that the following should be executed.

    $Acl = Get-ACL C:\
    $Acl.RemoveAccessRule($Acl.Access | Where{$_.IdentityReference -like "*Creator*"})
    $Acl.RemoveAccessRule($Acl.Access | Where{$_.IdentityReference -like "*Users*" -and $_.FileSystemRights -notlike '*Read*'}
    $Acl | Set-ACL C:\​

The permissions should looks similar to below:

    //NTFS Permissions Desired State
<img src='https://github.com/davesil2/Scripts/blob/master/images/Windows%20Server%20Installation%20-%20NTFS%20Permissions.png' width='640' height='422'>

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

    //Pictures to change PageFile
<img src='https://github.com/davesil2/Scripts/blob/master/images/Windows%20Server%20Installation%20-%20Page%20File.png' width='356' height='467'>

​​Likewise you can also make the changes in the Windows Explorer with updating from Server Properties as shown in the desired state picture.

​**Windows Updates​​**

It is appropriate to have a proper solution for patching at regular and needed intervals.  However, in order to ensure the best state for security and stability, we should install all of the latest updates.  This will help make sure nothing is missed.

There are several different ways of installing Windows updates for 2012 and 2016 Server OS

​* sconfig - command line tool for Windows Server Core (also works in non-core)
  - Select option 6 to Download and install the latest updates
* Control Panel for Updates
* PowerShell (must be on the server to execute the download and update part - remote does not work)

Using sconfig, the screens would look something like this:

    //Picture of sConfig
<img src='https://github.com/davesil2/Scripts/blob/master/images/Windows%20Server%20Install%20-%20sconfig.png' width='540' height='275'>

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

### Computer Configuration
GPO Path | Name | Setting | Explanation
-------- | ---- | ------- | -----------
\Control Panel\Personalization | Force a specific default lock screen image | Enabled | Value: \\\domain.local\netlogon\programs\dark-blue-gray-background.jpg
\Network\Background Intelligent Transfer Service (BITS) | Limit the maximum network bandwidth for BITS background transfers | Disabled | 
\Network\Network Connections | Do not show the "local access only" network icon | Enabled | 
\Network\SNMP | Specify communities | Enabled | Value: <SNMP Community>
\Network\SNMP | Specify permitted managers | Enabled | Value: <SNMP Server IP>
\Network\TCPIP Settings\IPv6 Transition Technologies | Set 6to4 State | Disabled | 
\Network\TCPIP Settings\IPv6 Transition Technologies | Set IP-HTTPS State | Disabled | 
\Network\TCPIP Settings\IPv6 Transition Technologies | Set ISATAP State | Disabled | 
\Network\TCPIP Settings\IPv6 Transition Technologies | Set Teredo State | Disabled | 
\System\Filesystem\NTFS | Enable NTFS pagefile encryption | Disabled | 
\System\Filesystem\NTFS | Do not allow compression on all NTFS volumes | Enabled | 
\System\Filesystem\NTFS | Do not allow encryption on all NTFS volumes | Enabled | 
\System\Logon | Show first sign-in animation  | Disabled | 
\System\Logon | Turn off Windows Startup sound | Enabled | 
\System\Logon | Do not display the Getting Started welcome screen at logon | Enabled | 
\System\Power Management | Specify a custom active power plan | Enabled | Value: 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
\System\Power Management | Select an active power plan | Enabled | Value: High Performance Plan
\System\Remote Assistance | Configure Offer Remote Assistance | Disabled | 
\System\Server Manager | Do not display Initial Configuration Tasks window automatically at logon | Enabled | 
\System\Server Manager | Do not display Server Manager automatically at logon | Enabled | 
\System\User Profiles | Delete user profiles older than a specified number of days on system restart | Enabled | Value: 60
\Windows Components\AutoPlay Policies | Turn off Autoplay | Enabled | Value: All Drives
\Windows Components\Edge UI | Disable help tips | Enabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Connections | Allow users to connect remotely by using Remote Desktop Services | Enabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Device and Resource Redirection | Allow audio and video playback redirection | Disabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Device and Resource Redirection | Allow audio recording redirection | Disabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Device and Resource Redirection | Do not allow COM port redirection | Enabled |
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Device and Resource Redirection | Do not allow LPT port redirection | Enabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Remote Session Environment | Remove "Disconnect" option from Shut Down dialog | Enabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Remote Session Environment | Remove Windows Security item from Start menu | Enabled | 
\Windows Components\Remote Desktop Services\Remote Desktop Session Host\Security | Set client connection encryption level | Enabled | Value: High Level
\Windows Components\Windows Calendar | Turn off Windows Calendar | Enabled | 
\Windows Components\Windows Logon Options | Display information about previous logons during user logon | Disabled | 
\Windows Components\Windows Mail | Turn off the communities features | Enabled | 
\Windows Components\Windows Mail | Turn off Windows Mail application | Enabled | 
\Windows Components\Windows PowerShell | Turn on Script Execution | Enabled | Value: Allow all Scripts
\Windows Components\Windows Remote Management (WinRM)\WinRM Client | Allow CredSSP authentication | Enabled | 
\Windows Components\Windows Remote Management (WinRM)\WinRM Service | Allow unencrypted traffic | Disabled |
\Windows Components\Windows Remote Management (WinRM)\WinRM Service | Allow remote server management through WinRM | Enabled | Value: IPv4 = *, IPv6 = <empty>
\Windows Components\Windows Remote Shell | Specify maximum amount of memory in MB per Shell | Enabled | Value: 750
\Windows Components\Windows Update | Configure Automatic Updates | Disabled | 
\Windows Components\Windows Update | Specify intranet Microsoft update service location | Disabled | 
\Windows Components\Windows Update | Allow non-administrators to receive update notifications | Disabled | 
\Windows Components\Windows Update | Allow Automatic Updates immediate installation | Disabled | 
\Windows Components\Windows Update | Turn on recommended updates via Automatic Updates | Disabled | 
\Windows Components\Windows Update | Reschedule Automatic Updates scheduled installations | Disabled | 
\Windows Components\Windows Update | Do not display 'Install Updates and Shut Down' option in Shut Down Windows dialog box | Enabled | 
\Windows Components\Windows Update | Do not adjust default option to 'Install Updates and Shut Down' in Shut Down Windows dialog box | Enabled | 
\Windows Components\Windows Update | Automatic Updates detection frequency | Disabled | 