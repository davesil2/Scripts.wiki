Below is an example script that uses Array Based Values as Input to create a new server.

    Basic Process:

        * New-VMFromTemplate
        * Add-VMtoDomain
        * Add-DisktoVM
        * New-SSLCertificate
        * Enable-WSMANwithSSL

    Web Server:

        * Install-IISServer

    SQL Server:

        Prep Work:
        * New-SQLServiceAccount
        * New-ADGroupforSQL (SysAdminGroup)
        * New-ADGroupforSQL (File Share Group)
        * Grant-ServerAccess (SysAdminGroup to local Groups)
        * Grant-ServerAccess (Service Account to local Groups)
        
        Install SQL:
        * Install-SQLServer

        Configure SQL:
        * Set-SSLforSQLServer
        * Set-ADAccountLogon (Limit Service Account logon)
        * Set-SQLListener
        * Grant-SQLServiceRights (SysAdminGroup remote rights to restart service)
        * Enable-FSRMforSQL (limit file type writes)

        Configure Instance:
        * Set-MemConfig
        * Set-SQLBackupConfig
        * Set-SQLJobHistory
        * New-DBMailOperator (where to send notifications)
        * Set-DBMail
        * Set-DBConfig (Recovery Model, File Size, File Growth)
        * Add-DBExecRole
        * Set-SQLMaintenanceJobs

**Note: See the individual functions Help for more details

```PowerShell
# Variables
$ADDomainDN = (Get-ADDomain).DistinguishedName
$ADDomainFQDN = (Get-ADDomain).DNSRoot
$Certs = (Get-Item C:\Certs).Fullname

# Get Credentials
if (-Not $vCenterCreds) {$vCenterCreds = (Get-Credential "Administrator@$addomainfqdn")}
if (-Not $ServerOSCreds) {$ServerOSCreds = (Get-Credential 'administrator')}
if (-Not $Domaincreds) {$DomainCreds = $vCenterCreds}

# Import Function from Github
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/VM%20Provisioning%20Functions.ps1').content -join [environment]::newline)
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/SQL%20Install%20and%20Config%20Functions.ps1').content -join [environment]::newline)

# Create Array Variable for Servers to be created and their properties
$Array = (
    [PSCustomObject]@{
        vCenterFQDN = 'vcenter.domain.com';
        vCenterCluster = 'vCenter Cluster';
        vCenterDatastore = 'Datastore01';
        ServerName = 'Server01';
        ServerIPAddressCIDR = '10.0.0.25/24';
        vCenterTemplate = '2016';
        vCenterCustomizationSpec = 'PowerCLI - Windows';
        ServerPurpose = 'Server Build Example - Application Server';
        ServerTeamOwner = 'TeamOwner@domain.com';
        ADGroupAdminMembers = ('Windows Server Admins');
        ADServerOUPath = "OU=Prod,OU=Servers,$ADDomainDN";
        ADGroupOUPath = "OU=Server Groups,OU=EnterpriseAdmin,$ADDomainDN"
        WebServer=$false;
        SQLServer=$False;
        Disks=(
            [PSCustomObject]@{
                DiskPath = 'E:\';
                DiskSizeGB = '10';
            }
        );
    },
    [PSCustomObject]@{
        vCenterFQDN = 'vcenter.domain.com';
        vCenterCluster = 'vCenter Cluster';
        vCenterDatastore = 'Datastore01';
        ServerName = 'Server02';
        ServerIPAddressCIDR = '10.0.0.26/24';
        vCenterTemplate = '2016';
        vCenterCustomizationSpec = 'PowerCLI - Windows';
        ServerPurpose = 'Server Build Example - Web Server';
        ServerTeamOwner = 'TeamOwner@domain.com';
        ADGroupAdminMembers = ('Windows Server Admins');
        ADServerOUPath = "OU=Prod,OU=Servers,$ADDomainDN";
        ADGroupOUPath = "OU=Server Groups,OU=EnterpriseAdmin,$ADDomainDN"
        WebServer=$true;
        SQLServer=$False;
        Disks=(
            [PSCustomObject]@{
                DiskPath = 'E:\';
                DiskSizeGB = '10';
            }
        );
    },
    [PSCustomObject]@{
        vCenterFQDN = 'vcenter.domain.com';
        vCenterCluster = 'vCenter Cluster';
        vCenterDatastore = 'Datastore01';
        ServerName = 'Server03';
        ServerIPAddressCIDR = '10.0.0.26/24';
        vCenterTemplate = '2016';
        vCenterCustomizationSpec = 'PowerCLI - Windows';
        ServerPurpose = 'Server Build Example - Application Server';
        ServerTeamOwner = 'TeamOwner@domain.com';
        ADGroupAdminMembers = ('Windows Server Admins');
        ADServerOUPath = "OU=Prod,OU=Servers,$ADDomainDN";
        ADGroupOUPath = "OU=Server Groups,OU=EnterpriseAdmin,$ADDomainDN"
        WebServer=$false;
        SQLServer=$true;
        Disks=(
            [PSCustomObject]@{
                DiskPath = 'E:\';
                DiskSizeGB = '10';
                DiskLabel = '';
            },
            [PSCustomObject]@{
                DiskPath = 'E:\MSSQL14.MSSQLSERVER';
                DiskSizeGB = '10';
                DiskLabel = 'E:\MSSQL14.MSSQLSERVER';
                AllocationUnitSize = '64Kb';
            },
            [PSCustomObject]@{
                DiskPath = 'E:\SQLDATA01';
                DiskSizeGB = '20';
                DiskLabel = 'E:\SQLDATA01';
                AllocationUnitSize = '64Kb';
            },
            [PSCustomObject]@{
                DiskPath = 'E:\SQLLOGS01';
                DiskSizeGB = '10';
                DiskLabel = 'E:\SQLLOGS01';
                AllocationUnitSize = '64Kb';
            },
            [PSCustomObject]@{
                DiskPath = 'E:\TDBDATA01';
                DiskSizeGB = '10';
                DiskLabel = 'E:\TDBDATA01';
                AllocationUnitSize = '64Kb';
            },
            [PSCustomObject]@{
                DiskPath = 'E:\TDBLOGS01';
                DiskSizeGB = '10';
                DiskLabel = 'E:\TDBLOGS01';
                AllocationUnitSize = '64Kb';
            }
        );
        svcAccountOUPath="OU=Service Accounts,OU=EnterpriseAdmin,$ADDomainDN";
        SysAdminOUPath = "OU=SQL Groups,OU=EnterpriseAdmin,$ADDomainDN";
        FSAdminOUPath = "OU=File Share Groups,OU=EnterpriseAdmin,$ADDomainDN";
        SMTPRelay = 'smtp.domain.com';
        OperatorName = 'DBA Team Operator';
        OperatorEmailAddress = "DBATeam@$ADDomainFQDN";
        SQLISOPath = '\\domain.com\Software\SW_DVD9_NTRL_SQL_Svr_Standard_Edtn_2017_64Bit_English_OEM_VL_X21-56945.ISO'
        SQLInstallKey = '00000-00000-00000-00000-00000';
        SQLAdminGroupMembers = ('SQL Admins');
        FSAdminGroupMembers = ('FS Admins');
        SQLInstanceName = 'MSSQLSERVER'
    }
)

foreach ($_Server in $Array) {
    Write-Host ('{0}: Starting to Create "{1}"' -f (get-date).tostring(),$_Server.ServerName)

    # Create VM from Template
    $_Server | New-VMfromTemplate `
        -vCenterCreds $vCenterCreds `
        -ErrorAction Stop `
        -Verbose
    
    # Add VM to Domain
    Add-VMtoDomain `
        -vCenterFQDN $_Server.vCenterFQDN `
        -vCenterCreds $vCenterCreds `
        -DomainCreds $DomainCreds `
        -ServerName $_Server.ServerName `
        -ServerOSCreds $ServerOSCreds `
        -ADGroupAdminMembers $_Server.ADGroupAdminMembers `
        -ADServerOUPath $_Server.ADServerOUPath `
        -ADGroupOUPath $_Server.ADGroupOUPath `
        -ErrorAction Stop `
        -Verbose

    # Create Disks, Add to VM, Partition/format/mount
    $_Server.Disks | Add-DisktoVM `
        -vCenterFQDN $_Server.vCenterFQDN `
        -vCenterCreds $vCentercreds `
        -DomainCreds $DomainCreds `
        -ServerName $_Server.ServerName `
        -ErrorAction Continue `
        -Verbose

    # Create SSL Certificate
    New-SSLCertificate `
        -Name $_Server.ServerName `
        -TemplateName 'WebServer' `
        -Organization 'Domain' `
        -OutputPath ('{0}\{1}' -f $Certs, $_Server.ServerName) `
        -OverwriteExisting $true `
        -Verbose

    # configure SSL for WSMAN using cert
    Enable-WSMANwithSSL `
        -ServerName $_server.ServerName `
        -ServerCreds $DomainCreds `
        -PathtoPFXFile ('{0}\{1}\{1}.pfx' -f $Certs, $_server.ServerName) `
        -PFXPassword 'testpassword' `
        -Verbose

    if ($_Server.WebServer) {
        # Configure IIS on Server
        Install-IISServer `
            -ServerName $_Server.ServerName `
            -AdminCreds $Domaincreds `
            -ConfigureCertWMSVC $true `
            -Verbose
    }

    # Install SQL
    if ($_Server.SQLServer) {
        # Set Variables
        $svcAccountName = ('s-{0}' -f $_Server.ServerName.ToUpper())
        $SysAdminGroup = ('SQL_{0}_SysAdmin' -f $_Server.ServerName.ToUpper())
        $FSAdminGroup = ('FS_{0}-DataAccess$_Modify' -f $_Server.ServerName.ToUpper())

        #Create Service Account
        $_svcAccountCreds = New-SQLServiceAccount `
            -svcAccountName $svcAccountName `
            -svcAccountOUPath $_Server.svcAccountOUPath `
            -DomainCreds $DomainCreds `
            -ServerName $_server.ServerName `
            -Verbose

        # Save Credentials
        ('{0};{1}' -f $_svcAccountCreds.UserName,$_svcAccountCreds.GetNetworkCredential().Password) | out-file ('{0}-svcAccount.txt' -f $_Server.ServerName)

        #Create SysAdmin Group
        New-ADGroupForSQL `
            -GroupName $SysAdminGroup `
            -DomainCreds $Domaincreds `
            -GroupOUPath $_Server.SysAdminOUPath `
            -GroupMembers @($_Server.SysAdminGroupMembers) `
            -Verbose

        #Create File Share Group
        New-ADGroupForSQL `
            -GroupName $FSAdminGroup `
            -DomainCreds $Domaincreds `
            -GroupOUPath $_Server.FSAdminOUPath `
            -GroupMembers @($_Server.FSAdminGroupMembers, $SysAdminGroup,$svcAccountName) `
            -Verbose

        #Add SysAdmin Group to local Groups
        Grant-ServerAccess `
            -ServerName $_Server.ServerName `
            -ServerCreds $Domaincreds `
            -Member $SysAdminGroup `
            -LocalGroups @('Event Log Readers','Performance Monitor Users','Distributed COM Users','WinRMRemoteWMIUsers__','Remote Management Users') `
            -Verbose

        #Add Service Account to 'Remote Management Users'
        Grant-ServerAccess `
            -ServerName $_Server.ServerName `
            -ServerCreds $Domaincreds `
            -Member $svcAccountName `
            -LocalGroups ('Remote Management Users') `
            -Verbose

        #Install SQL Server
        Install-SQLServer -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -SQLISOPath $_Server.SQLISOPath `
            -SQLInstallKey $_Server.SQLInstallKey `
            -SvcAccountCreds $_svcAccountCreds `
            -SysAdminGroup $SysAdminGroup `
            -FileShareGroup $FSAdminGroup `
            -CreateMissingDirectories $true `
            -Verbose

        $_thumbprint = (Invoke-Expression "openssl x509 -in '$((Get-Item ('{0}\{1}\*.crt' -f $Certs,$_server.ServerName)).fullname)' -noout -fingerprint").split('=')[1].replace(':','')
        
        #Copy Cert over to Server
        #Install SSL Cert as Svc Account
        
        #Configure SSL for SQL
        Set-SSLforSQLServer -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -svcAccountCreds $_svcAccountCreds `
            -SSLthumbprint $_thumbprint `
            -Verbose
            #-PFXFilePath ('{0}\{1}\{1}.pfx' -f $certs,$_server.ServerName) `
            #-PFXPassword (convertto-securestring  'testpassword' -AsPlainText -Force) `

        #Change SQLPS Execution Policy
        $_Server | Set-SQLPSExecutionPolicy `
            -ServerCreds $DomainCreds `
            -Verbose

        #Limit service Account logon
        Set-AccountLogon `
            -svcAccountName $svcAccountName `
            -DomainCreds $DomainCreds `
            -AllowedMachines ($_Server.ServerName) `
            -Verbose

        #Configure SQL Server Listeners (enable TCP, disable named pipes)    
        Set-SQLListener `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -EnableTCP `
            -Verbose

        #Grant Delegated Remote Management of Specified Services to Group
        Grant-SQLServiceRights `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -GroupName $SysAdminGroup `
            -ServiceNames ('MSSQLSERVER','MSSQLFDLauncher','SQLServerAgent','SQLBrowser','SQLWriter') `
            -Verbose

        #Configure FSRM File Screen to control file types on disks
        Enable-FSRMforSQL `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -SMTPRelay $_Server.SMTPRelay `
            -AdminEmailAddress $_Server.OperatorEmailAddress `
            -Verbose

        #configure memory max settings
        Set-SQLMemConfig `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -Verbose

        #Configure Backup Settings
        Set-SQLBackupConfig `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -DefaultBackupPath ('\\corp.dupagemd.com\Backup\SQLTemp\{0}' -f $Server.ServerName) `
            -SQLInstance $_Server.SQLInstanceName
            -Verbose

        #Configure Job History    
        Set-SQLJobHistory `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -SQLInstance $_Server.SQLInstanceName `
            -Verbose

        #Configure Operator on Job Server    
        New-DBMailOperator `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -OperatorName $_Server.OperatorName `
            -OperatorEmailAddress $_Server.OperatorEmailAddress `
            -Verbose

        #Setup DB Mail on Job Server    
        Set-DBMail `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -DBMailAccountSMTPRelay $_Server.SMTPRelay `
            -Verbose

        #Configure DB's with Simple Recovery Model and 100MB File/Growth size
        Set-DBConfig `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -Verbose

        #Add DBExec Role to DB's
        Add-DBExecRole `
            -ServerName $_Server.ServerName `
            -ServerCreds $DomainCreds `
            -Verbose

        # Configure Maintenance Jobs for SQL Server (CheckDB, Rebuild/Reorganize Indexes, Backup DB, Backup Log files, Fix File Sizes)
        Set-SQLMaintenanceJobs `
            -ServerName $_Server.ServerName `
            -ServerCreds $Domaincreds `
            -OperatorName $_Server.OperatorName `
            -Verbose
    }

    Write-Host ('{0}: Completed creating "{1}"' -f (get-date).tostring(),$_Server.ServerName)
}
```