Check the function help for more details.  This is intended as a quick help to walk through some options.

## Simple Server Provisioning

The example below is simply creating a VM, Joining the Domain, Adding a Data Disk, Setting up WSMAN with SSL

```Powershell
$vCenterCreds = (Get-Credential 'administrator@domain.local')
$ServerOSCreds = (Get-Credential 'administrator')
$DomainCreds = (Get-Credential 'administrator@domain.local')

Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/VM%20Provisioning%20Functions.ps1').content -join [environment]::newline)

New-VMfromTemplate -vCenterFQDN 'vcenter.domain.local' `
   -vCenterCreds $vCenterCreds `
   -vCenterCluster 'Cluster01' `
   -vCenterDatastore 'DatastoreCluster01' `
   -ServerName 'SERVER01' `
   -ServerIPAddressCIDR '10.0.0.10/24' `
   -vCenterTemplate '2016' `
   -vCenterCustomizationSpec 'PowerCLI - Windows'

Add-VMtoDomain -vCenterFQDN 'vcenter.domain.local' `
   -vCenterCreds $vCenterCreds `
   -DomainCreds $DomainCreds `
   -ServerName 'SERVER01' `
   -ServerOSCreds $ServerOSCreds `
   -ADGroupAdminMembers ('User01','Admin01') `
   -ADServerOUPath 'OU=Servers,DC=domain,DC=local' `
   -ADGroupOUPath 'OU=Groups,DC=domain,DC=local'

Add-DisktoVM -vCenterFQDN 'vcenter.domain.local' `
   -vCenterCreds $vCentercreds `
   -DomainCreds $DomainCreds `
   -ServerName 'SERVER01' `
   -ServerDiskPath 'E:\' `
   -ServerDiskSizeGB 10 `

New-SSLCertificate -Name 'SERVER01' `
   -Template 'WebServer' `
   -Organization 'Contoso'

Enable-WSMANwithSSL -ServerName 'SERVER01' `
   -ServerCreds $ServerOSCreds `
   -PathtoPFXFile (get-item '.\SERVER01.Domain.local\Server01.pfx') `
   -PFXPassword 'testpassword'
```

## Multiple Servers Provisioning

The example below is similar to the Simple Server Provisioning with the addition of doing this for 2 differen servers.

Note the object array that also has an object array of disks that are stepped through in a foreach loop.

```Powershell
$vCenterCreds = (Get-Credential 'administrator@domain.local')
$ServerOSCreds = (Get-Credential 'administrator')
$DomainCreds = (Get-Credential 'administrator@domain.local')

$OutputRoot = 'C:\Certs'

$Array = @()

# Get Functions for provisioning
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/VM%20Provisioning%20Functions.ps1').content -join [environment]::newline)
Invoke-Expression ((Invoke-WebRequest -UseBasicParsing 'https://raw.githubusercontent.com/davesil2/Scripts/master/Global%20Functions.ps1').content -join [environment]::newline)

$Array += New-Object psobject -Property @{
    vCenterFQDN='vcenter.domain.local';
    vCenterCreds=$vCenterCreds;
    vCenterCluster='Cluster01';
    vCenterDatastore='DatastoreCluster01';
    ServerName='SERVER01';
    ServerIPAddressCIDR='10.0.0.10/24';
    vCenterTemplate='2016';
    vCenterCustomizationSpec='PowerCLI - Windows';
    ServerOSCreds=$ServerOSCreds;
    ADGroupAdminMembers=('User01','AdminGroup01');
    ADServerOUPath='OU=Servers,DC=domain,DC=local';
    ADGroupOUPath='OU=Groups,DC=domain,DC=local';
    Disks=(
       [[PSCustomObject]@{
          ServerDiskPath='E:\';
          ServerDiskSize=10;
       }]
    )
}

$Array += New-Object psobject -Property @{
    vCenterFQDN='vcenter.domain.local';
    vCenterCluster='Cluster01';
    vCenterDatastore='DatastoreCluster01';
    ServerName='SERVER02';
    ServerIPAddressCIDR='10.0.0.11/24';
    vCenterTemplate='2016';
    vCenterCustomizationSpec='PowerCLI - Windows';
    ServerOSCreds=$ServerOSCreds;
    ADGroupAdminMembers=('User02','AdminGroup02');
    ADServerOUPath='OU=Servers,DC=domain,DC=local';
    ADGroupOUPath='OU=Groups,DC=domain,DC=local';
    Disks=(
       [[PSCustomObject]@{
          ServerDiskPath='E:\';
          ServerDiskSize=10;
       }],
       [[PSCustomObject]@{
          ServerDiskPath='E:\MSSQL14.MSSQLSERVER';
          ServerDiskSize=10;
       }],
       [[PSCustomObject]@{
          ServerDiskPath='E:\SQLDATA01';
          ServerDiskSize=20;
       }],
       [[PSCustomObject]@{
          ServerDiskPath='E:\SQLLOGS01';
          ServerDiskSize=10;
       }],
       [[PSCustomObject]@{
          ServerDiskPath='E:\TDBDATA01';
          ServerDiskSize=10;
       }],
       [[PSCustomObject]@{
          ServerDiskPath='E:\TDBLOGS01';
          ServerDiskSize=10;
       }]
    )
}

foreach ($Server -in $array) {
    New-VMfromTemplate -vCenterFQDN $Server.vCenterFQDN `
      -vCenterCreds $vCenterCreds `
      -vCenterCluster $Server.vCenterCluster `
      -vCenterDatastore $Server.vCenterDataStore `
      -ServerName $Server.ServerName `
      -ServerIPAddressCIDR $Server.ServerIPAddressCIDR `
      -vCenterTemplate $Server.vCenterTemplate `
      -vCenterCustomizationSpec $Server.vCenterCustomizationSpec

   Add-VMtoDomain -vCenterFQDN $Server.vCenterFQDN `
      -vCenterCreds $vCenterCreds `
      -DomainCreds $DomainCreds `
      -ServerName $Server.ServerName `
      -ServerOSCreds $ServerOSCreds `
      -ADGroupAdminMembers $Server.ADGroupAdminMembers `
      -ADServerOUPath $Server.ADServerOUPath `
      -ADGroupOUPath $Server.ADGroupOUPath

   foreach ($disk in $server.disks) {
      Add-DisktoVM -vCenterFQDN $Server.vCenterFQDN `
         -vCenterCreds $vCentercreds `
         -DomainCreds $DomainCreds `
         -ServerName $Server.ServerName `
         -ServerDiskPath $Server.ServerDiskPath `
         -ServerDiskSizeGB $Server.ServerDiskSizeGB
   }

   New-SSLCertificate -Name $Server.ServerName `
      -Template 'WebServer' `
      -Organization 'Contoso' `
      -OutputPath ('{0}\{1}' -f $OutputRoot,$ServerName)

   Enable-WSMANwithSSL -ServerName $Server.ServerName `
      -ServerCreds $DomainCreds `
      -PathtoPFXFile ('{0}\{1}\{1}.pfx'-f $OutputRoot,$ServerName) `
      -PFXPassword 'testpassword'
}

```

