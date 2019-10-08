# VM Provisioning Functions

The functions in this ps1 script are designed to be modular and reuable.  The functions are broken down into the following:

## New-VMfromTemplate

This function provides a path to generate a VM with a consisten set of results.  In order to use this function there are some Pre-Setup components that are needed:

* Server Template
* Customization Specs

### Server Template

While there are no specific requirements for the Server Template other than Windows Server Installed and ready for customization, the process is documented in the wiki page https://github.com/davesil2/Scripts/wiki/Windows-Server-Installation

Some of the highlights:

* Default Hardware - 2CPU, 4GB Memory, 50 GB HD
* Default Features - .Net 3.5, .Net 4.x, SNMP
* Default Page File - 4 GB Starting, 8GB Maximum
* Default C:\ ACL - Remove Creator Owner and Users
* Window Updates Installed
* Image Cleanup with Dism
* Windows Management Framework 5.1 (ie. PowerShell 5.1)

If you are preferring to use Linux, there are a few pre-requisites besides the template and customization spec needed.  The details of the OS Installation process are also available on the wiki page https://github.com/davesil2/Scripts/wiki/Linux-Server-Installation

Some of the highlights:

* Default Hardware - 2CPU, 4GB Memory, 50 GB HD
* Default Packages - [Packages](https://github.com/davesil2/Scripts/wiki/Linux-Server-Installation#install-common-packages)
* Configure NTP Server
* Disable Firewall
* Configure Sudoers
* Disable SELinux
* Disable Log Rotation
* Configure SSH
* Microsoft Packages
* Configure SNMP
* Install PBIS (Power Broker Identity Services)
* Configure Nano
* Configure Keepalive
* Configure Cron Jobs



### Customization Specs

