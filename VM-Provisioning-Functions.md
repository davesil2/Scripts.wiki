The functions in this ps1 script are designed to be modular and reuable.  The functions are broken down into the following:

* New-VMfromTemplate
* Add-VMtoDomain
* Add-DisktoVM
* New-SSLCertificate
* Enable-WSMANwithSSL

Each function is separated to allow segmented automation as needed.  See [VM Provisioning Examples](https://github.com/davesil2/Scripts/wiki/VM-Provisioning-Examples)

## New-VMfromTemplate Function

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

Customization Specs in VMware vCenter allow updating the template image to match the desired target VM.  There are several components expected from the cutomization spec that will by used in for this function:

* Computer Name is Derived from the VM Name
* There is only 1 Network Adapter Configuration

Of course, you will need a Linux Customization Spec for Linux machines and a Windows Customization Spec for Windows machines.

## Add-VMtoDomain Function

While joining a machine to the domain is not a "hard" process, there are several steps that as a matter of standards are ideal:

* Computer goes to correct OU
* Computer Administrator Access assigned through AD group
* Trust machine for delegation
* Match Network Adapter to PortGroup Name

### Computer goes to correct OU

Often computers are joined to the domain and then either need to manually be moved to the correct OU or are left in the default OU where GPO is not applied or not applied properly.  Joining to the proper OU ensures that the Server gets the settings desired and the function allows you to specify the OU to place the Server in.

### Computer Administrator Access assigned through AD group

At discresion of the Administrators in the environment, this function will create an AD group (ideally specific to that server) and add the group to the administrators group on the local server.  This affords quick granting and removal of rights and if the naming convention is done well, quick identification of who has what rights.

See [Group Naming Convention](https://github.com/davesil2/Scripts/wiki/Group-Naming-Convention.md)

### Trust machine for delegation

This option simply allows the computer account to be trusted for delegation of kerberos credentials.  Be sure you understand the security implications when enabling.

The major benefit here is that when using powershell remoting with kerberos authentication, network resources can still be accessed as the user you are connected to the session with.

### Match Network Adapter to PortGroup Name

This may seem like a novelty but can be helpful when identifying network adapters on the machine.

## Add-DisktoVM Function

As the name indicates, this will add a disk to a VM.  Certainly not a difficult task.  However, it does require interaction with the operating system as well as vCenter.  This function combines those into one command and includes cleanup of permissions on the disk.

## New-SSLCertificate Function

This function will create all of the certificate files needed:

* Private Key
* Certificate Request (CSR)
* Signed Certificate (from CA or Self)
* PFX/PKCS12 File with password

The output can then be used as needed.  Enable-WSMANwithSSL uses the PFX file to import the public/private key pair into the Certificate store enabling WSMAN/PSRemoting with SSL using that thumbprint.

**Note: Several solutions us SSL with WSMAN to get data using basic credentials which requires SSL by default

## Enable-WSMANwithSSL Function

This function will enable WSMAN/PSremoting on the remote machine if not enable and provided Access through vCenter and then install the PFX public/private key pair on that machine and configure the SSL Listener for WSMAN/PSremoting.