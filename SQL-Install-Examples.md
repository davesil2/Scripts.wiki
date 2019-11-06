Check the function help for more details.  This is intended as a quick help to walk through some options.

## Basic SQL Install

Each function is configured to be run on it's own (with supporting function).  The settings can be adjusted as desired as well as excluded if needed.

This assumes that you have run the entire script to create all of the functions from "SQL Install and Configure Functions"

Functions Used are:

### SQL Support Functions
* Test-PSRemoting
* Test-PSModuleInstalled
* Test-SQLConnection
* Test-SQLDBExists
### Generic Support Functions
* Test-Credential
* Install-SSLCertificate
* Get-RandomPassword
* Test-Ping
* Test-Port
### SQL Install Supporting Function
* New-SQLServiceAccount
* New-ADGroupforSQL
* Grant-ServerAccess
* Set-AccountLogon
### SQL Config Supporting functions
* Set-DBMail
* New-DBMailOperator
* Set-DBConfig
* Add-DBExecRole
* Set-SSLforSQLServer
* Set-SQLMemConfig
* Set-SQLBackupConfig
* Set-SQLJobHistory
* Set-SQLPSExecutionPolicy
* Set-SQLListener
* Grant-SQLServiceRights
* Enable-FSRMforSQL

``` PowerShell
# Get Functions needed for provisioning
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/Global%20Functions.ps1').content -join [environment]::newline)
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/SQL%20Install%20and%20Config%20Functions.ps1').content -join [environment]::newline)

$DomainCred = (Get-Credential 'administrator@domain.com')

$ServerName = 'SQLSERVER01'
$ServerCreds = $Domaincreds
$OperatorName = 'Server Team'
$OperatorEmailAddress = 'serverteam@domain.com'
$svcAccountName = ('s-{0}' -f $ServerName.ToUpper())
$svcAccountOUPath = 'OU=Service Accounts,OU=EnterpriseAdmin,DC=domain,DC=com'
$SysAdminGroup = ('SQL_{0}_SysAdmin' -f $ServerName.ToUpper())
$SysAdminOUPath = 'OU=SQL Groups,OU=Enterprise,DC=domain,DC=com'
$FSAdminGroup = ('FS_{0}-DataAccess$_Modify' -f $ServerName.toupper())
$FSAdminOUPath = 'OU=File Share Groups,OU=Enterprise,DC=domain,DC=com'
$SMTPRelay = 'smtp.domain.com'
$SQLISOPath = '\\domain.com\software\sqlserver2016.iso'
$SQLInstallKey = '22222-00000-00000-00000-00000'


#Create Service Account
$svcAccountCreds = New-SQLServiceAccount -svcAccountName $svcAccountName `
    -svcAccountOUPath $svcAccountOUPath
    -DomainCreds $DomainCreds

#Create SysAdmin Group
New-ADGroupForSQL -GroupName $SysAdminGroup `
    -DomainCreds $Domaincreds 
    -GroupOUPath $SysAdminOUPath 
    -GroupMembers ('SQL Admins')

#Create File Share Group
New-ADGroupForSQL -GroupName $FSAdminGroup `
    -DomainCreds $Domaincreds 
    -GroupOUPath $FSAdminOUPath 
    -GroupMembers ('FS Admins',$SysAdminGroup,$svcAccountName)

#Add SysAdmin Group to local Groups
Grant-ServerAccess -ServerName $ServerName `
    -ServerCreds $Domaincreds
    -Member $SysAdminGroup `
    -localgroups ('Event Log Readers','Performance Monitor Users','Distributed COM Users','WinRMRemoteWMIUsers__','Remote Management Users')

#Add Service Account to 'Remote Management Users'
Grant-ServerAccess -ServerName $ServerName `
    -ServerCreds $Domaincreds
    -Member $svcAccountName `
    -localgroups ('Remote Management Users')

Install-SQLServer -ServerName $ServerName `
    -ServerCreds $ServerCreds `
    -SQLISOPath $SQLISOPath `
    -SQLInstallKey $SQLInstallKey `
    -SvcAccountCreds $svcAccountCreds `
    -SysAdminGroup $SysAdminGroup `
    -FileShareGroup $FileShareGroup `

#Configure SSL for SQL
Set-SSLforSQLServer -ServerName $ServerName `
    -ServerCreds $ServerCreds

#Change SQLPS Execution Policy
Set-SQLPSExecutionPolicy -ServerName $ServerName `
    -ServerCreds $ServerCreds

#Limit service Account logon
Set-AccoutLogon -svcAccountName $svcAccountName `
    -DomainCreds $Domaincreds 
    -AllowedMachines ($ServerName)

#Configure SQL Server Listeners (enable TCP, disable named pipes)    
Set-SQLListener -ServerName $ServerName `
    -ServerCreds $ServerCreds

#Grant Delegated Remote Management of Specified Services to Group
Grant-SQLServiceRights -ServerName $ServerName `
    -ServerCreds $ServerCreds `
    -GroupName $SysAdminGroup 

#Configure FSRM File Screen to control file types on disks
Enable-FSRMforSQL -ServerName $ServerName `
    -ServerCreds $ServerCreds `
    -SMTPRelay $SMTPRelay `
    -AdminEmailAddress $OperatorEmailAddress

#configure memory max settings
Set-SQLMemConfig -ServerName $ServerName `
    -ServerCreds $ServerCreds

#Configure Backup Settings
Set-SQLBackupConfig -Server $ServerName `
    -ServerCreds $ServerCreds
    -DefaultBackupPath ('\\domain.com\Backup\SQLTemp\{0}' -f $ServerName)

#Configure Job History    
Set-SQLJobHistory -Server $ServerName `
    -ServerCreds $ServerCreds

#Configure Operator on Job Server
New-DBMailOperator -ServerName $ServerName `
    -ServerCreds $ServerCreds `
    -OperatorName $OperatorName `
    -OperatorEmailAddress $OperatorEmailAddress

#Setup DB Mail on Job Server    
Set-DBMail -ServerName $ServerName `
    -ServerCreds $ServerCreds `
    -DBMailAccountSMTPRelay $SMTPRelay

#Configure DB's with Simple Recovery Model and 100MB File/Growth size
Set-DBConfig -ServerName $ServerName `
    -ServerCreds $ServerCreds

#Add DBExec Role to DB's
Add-DBExecRole -ServerName $ServerName `
    -ServerCreds $ServerCreds

```

