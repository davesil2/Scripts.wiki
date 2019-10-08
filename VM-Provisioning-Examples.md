# VM Provisioning Examples

Check the function help for more details.  This is intended as a quick help to walk through some options.

## Simple Server Provisioning

The example below is simply creating a VM, Joining the Domain, Adding a Data Disk, Setting up WSMAN with SSL

```Powershell
$vCenterCreds = (Get-Credential 'administrator@domain.local')
$ServerOSCreds = (Get-Credential 'administrator')
$DomainCreds = (Get-Credential 'administrator@domain.local')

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

```Powershell
$vCenterCreds = (Get-Credential 'administrator@domain.local')
$ServerOSCreds = (Get-Credential 'administrator')
$DomainCreds = (Get-Credential 'administrator@domain.local')

$Array = @()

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
    ServerDiskPath='E:\';
    ServerDiskSizeGB=10;
    Template='WebServer';
    Organization='Contoso';
    PathtoPFXFile=(get-item '.\Server01.Domain.local\Server01.pfx');
    PFXPassword='testpassword';
}
$Array += New-Object psobject -Property @{
    vCenterFQDN='vcenter.domain.local';
    vCenterCreds=$vCenterCreds;
    vCenterCluster='Cluster01';
    vCenterDatastore='DatastoreCluster01';
    ServerName='SERVER02';
    ServerIPAddressCIDR='10.0.0.10/24';
    vCenterTemplate='2016';
    vCenterCustomizationSpec='PowerCLI - Windows';
    ServerOSCreds=$ServerOSCreds;
    ADGroupAdminMembers=('User02','AdminGroup02');
    ADServerOUPath='OU=Servers,DC=domain,DC=local';
    ADGroupOUPath='OU=Groups,DC=domain,DC=local';
    ServerDiskPath='E:\';
    ServerDiskSizeGB=10;
    Template='WebServer';
    Organization='Contoso';
    PathtoPFXFile=(get-item '.\Server02.Domain.local\Server02.pfx');
    PFXPassword='testpassword';
}

foreach ($Server -in $array) {
    New-VMfromTemplate -vCenterFQDN $Server.vCenterFQDN `
      -vCenterCreds $Server.vCenterCreds `
      -vCenterCluster $Server.vCenterCluster `
      -vCenterDatastore $Server.vCenterDataStore `
      -ServerName $Server.ServerName `
      -ServerIPAddressCIDR $Server.ServerIPAddressCIDR `
      -vCenterTemplate $Server.vCenterTemplate `
      -vCenterCustomizationSpec $Server.vCenterCustomizationSpec

   Add-VMtoDomain -vCenterFQDN $Server.vCenterFQDN `
      -vCenterCreds $Server.vCenterCreds `
      -DomainCreds $Server.DomainCreds `
      -ServerName $Server.ServerName `
      -ServerOSCreds $Server.ServerOSCreds `
      -ADGroupAdminMembers $Server.ADGroupAdminMembers `
      -ADServerOUPath $Server.ADServerOUPath `
      -ADGroupOUPath $Server.ADGroupOUPath

   Add-DisktoVM -vCenterFQDN $Server.vCenterFQDN `
      -vCenterCreds $Server.vCentercreds `
      -DomainCreds $Server.DomainCreds `
      -ServerName $Server.ServerName `
      -ServerDiskPath $Server.ServerDiskPath `
      -ServerDiskSizeGB $Server.ServerDiskSizeGB `

   New-SSLCertificate -Name $Server.ServerName `
      -Template $Server.Template `
      -Organization $Server.Organization

   Enable-WSMANwithSSL -ServerName $Server.ServerName `
      -ServerCreds $Server.ServerOSCreds `
      -PathtoPFXFile $Server.PathtoPFXFile `
      -PFXPassword $Server.PFXPassword
}

```

