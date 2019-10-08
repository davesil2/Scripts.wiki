# VM Provisioning Examples

Check the function help for more details.  This is intended as a quick help to walk through some options.

## Simple Server Provisioning

> $vCenterCreds = (Get-Credential 'administrator@domain.local')
> $ServerOSCreds = (Get-Credential 'administrator')
> $DomainCreds = (Get-Credential 'administrator@domain.local')
>
>
> New-VMfromTemplate -vCenterFQDN 'vcenter.domain.local' `
>    -vCenterCreds $vCenterCreds `
>    -vCenterCluster 'Cluster01' `
>    -vCenterDatastore 'DatastoreCluster01' `
>    -ServerName 'SERVER01' `
>    -ServerIPAddressCIDR '10.0.0.10/24' `
>    -vCenterTemplate '2016' `
>    -vCenterCustomizationSpec 'PowerCLI - Windows'
>
>
> Add-VMtoDomain -vCenterFQDN 'vcenter.domain.local' `
>    -vCenterCreds $vCenterCreds `
>    -DomainCreds $DomainCreds `
>    -ServerName 'SERVER01' `
>    -ServerOSCreds $ServerOSCreds `
>    -ADGroupAdminMembers ('User01','Admin01') `
>    -ADServerOUPath 'OU=Servers,DC=domain,DC=local' `
>    -ADGroupOUPath 'OU=Groups,DC=domain,DC=local'
>
>
> Add-DisktoVM -vCenterFQDN 'vcenter.domain.local' `
>    -vCenterCreds $vCentercreds `
>    -DomainCreds $DomainCreds `
>    -ServerName 'SERVER01' `
>    -ServerDiskPath 'E:\' `
>    -ServerDiskSizeGB 10 `
>
> New-SSLCertificate -Name 'SERVER01' `
>    -Template 'WebServer' `
>    -Organization 'Contoso'
>    
>
> Enable-WSMANwithSSL -ServerName 'SERVER01' `
>    -ServerCreds $ServerOSCreds `
>    -PathtoPFXFile (get-item '.\SERVER01.Domain.local\Server01.pfx') `
>    -PFXPassword 'testpassword'
>

