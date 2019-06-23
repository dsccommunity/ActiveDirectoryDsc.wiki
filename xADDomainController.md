# xADDomainController

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DomainName** | Key | String | The FQDN of the domain the Domain Controller will be joining. ||
| **DomainAdministratorCredential** | Required | PSCredential | The 'PSCredential' object containing Domain Administrator rights to add the Domain Controller to the domain. ||
| **SafemodeAdministratorPassword** | Required | PSCredential | The 'PSCredential' object containing the password to use for DSRM. ||
| **DatabasePath** | Write | String | The path where the database will be stored. ||
| **LogPath** | Write | String | The path where the logs will be stored. ||
| **SysvolPath** | Write | String | The path where the Sysvol will be stored. ||
| **SiteName** | Write | String | The name of the site this Domain Controller will be added to. ||
| **InstallationMediaPath** | Write | String | The path of the media you want to use install the Domain Controller. ||
| **IsGlobalCatalog** | Write | Boolean | Specifies if the domain controller will be a Global Catalog (GC). ||
| **ReadOnlyReplica** | Write | Boolean | Indicates that the cmdlet installs the domain controller as an RODC for an existing domain. ||
| **AllowPasswordReplicationAccountName** | Write | String[]| Specifies an array of names of user accounts, group accounts, and computer accounts whose passwords can be replicated to this RODC. ||
| **DenyPasswordReplicationAccountName** | Write | String[]| Specifies the names of user accounts, group accounts, and computer accounts whose passwords are not to be replicated to this RODC.||
| **Ensure** | Read | String | The state of the Domain Controller. ||

## Description

The xADDomainController DSC resource will install and configure domain
controllers in Active Directory.

>**Note:** If the account used for the parameter `DomainAdministratorCredential`
>cannot connect to another domain controller, for example using a credential
>without the domain name, then the cmdlet `Install-ADDSDomainController` will
>seemingly halt (without reporting an error) when trying to replicate
>information from another domain controller.
>Make sure to use a correct domain account with the correct permission as
>the account for the parameter `DomainAdministratorCredential`.

## Examples

### Example 1

This configuration will add a domain controller to the domain
contoso.com.

```powershell
Configuration AddDomainControllerToDomainMinimal_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdministratorCredential
    )

    Import-DscResource -ModuleName PSDscResources
    Import-DscResource -ModuleName xActiveDirectory

    node localhost
    {
        WindowsFeature 'InstallADDomainServicesFeature'
        {
            Ensure = 'Present'
            Name   = 'AD-Domain-Services'
        }

        WindowsFeature 'RSATADPowerShell'
        {
            Ensure    = 'Present'
            Name      = 'RSAT-AD-PowerShell'

            DependsOn = '[WindowsFeature]InstallADDomainServicesFeature'
        }

        xWaitForADDomain 'WaitForestAvailability'
        {
            DomainName           = 'contoso.com'
            DomainUserCredential = $DomainAdministratorCredential
            RetryCount           = 10
            RetryIntervalSec     = 120

            DependsOn            = '[WindowsFeature]RSATADPowerShell'
        }

        xADDomainController 'DomainControllerMinimal'
        {
            DomainName                    = 'contoso.com'
            DomainAdministratorCredential = $DomainAdministratorCredential
            SafemodeAdministratorPassword = $DomainAdministratorCredential

            DependsOn                     = '[xWaitForADDomain]WaitForestAvailability'
        }
    }
}
```

### Example 2

This configuration will add a domain controller to the domain
contoso.com, specifying all properties of the resource.

```powershell
Configuration AddDomainControllerToDomainAllProperties_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdministratorCredential
    )

    Import-DscResource -ModuleName PSDscResources
    Import-DscResource -ModuleName xActiveDirectory

    node localhost
    {
        WindowsFeature 'InstallADDomainServicesFeature'
        {
            Ensure = 'Present'
            Name   = 'AD-Domain-Services'
        }

        WindowsFeature 'RSATADPowerShell'
        {
            Ensure    = 'Present'
            Name      = 'RSAT-AD-PowerShell'

            DependsOn = '[WindowsFeature]InstallADDomainServicesFeature'
        }

        xWaitForADDomain 'WaitForestAvailability'
        {
            DomainName           = 'contoso.com'
            DomainUserCredential = $DomainAdministratorCredential
            RetryCount           = 10
            RetryIntervalSec     = 120

            DependsOn            = '[WindowsFeature]RSATADPowerShell'
        }

        xADDomainController 'DomainControllerAllProperties'
        {
            DomainName                    = 'contoso.com'
            DomainAdministratorCredential = $DomainAdministratorCredential
            SafemodeAdministratorPassword = $DomainAdministratorCredential
            DatabasePath                  = 'C:\Windows\NTDS'
            LogPath                       = 'C:\Windows\Logs'
            SysvolPath                    = 'C:\Windows\SYSVOL'
            SiteName                      = 'Europe'
            IsGlobalCatalog               = $true

            DependsOn                     = '[xWaitForADDomain]WaitForestAvailability'
        }
    }
}
```

### Example 3

This configuration will add a domain controller to the domain
contoso.com using the information from media.

```powershell
Configuration AddDomainControllerToDomainUsingIFM_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdministratorCredential
    )

    Import-DscResource -ModuleName PSDscResources
    Import-DscResource -ModuleName xActiveDirectory

    node localhost
    {
        WindowsFeature 'InstallADDomainServicesFeature'
        {
            Ensure = 'Present'
            Name   = 'AD-Domain-Services'
        }

        WindowsFeature 'RSATADPowerShell'
        {
            Ensure    = 'Present'
            Name      = 'RSAT-AD-PowerShell'

            DependsOn = '[WindowsFeature]InstallADDomainServicesFeature'
        }

        xWaitForADDomain 'WaitForestAvailability'
        {
            DomainName           = 'contoso.com'
            DomainUserCredential = $DomainAdministratorCredential
            RetryCount           = 10
            RetryIntervalSec     = 120

            DependsOn            = '[WindowsFeature]RSATADPowerShell'
        }

        xADDomainController 'DomainControllerWithIFM'
        {
            DomainName                    = 'contoso.com'
            DomainAdministratorCredential = $DomainAdministratorCredential
            SafemodeAdministratorPassword = $DomainAdministratorCredential
            InstallationMediaPath         = 'F:\IFM'

            DependsOn                     = '[xWaitForADDomain]WaitForestAvailability'
        }
    }
}
```

### Example 4

This configuration will add a read-only domain controller to the domain
contoso.com and specify a list of account, whose passwords are allowed/denied for synchronisation.
```powershell
Configuration RODC_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $DomainAdministratorCredential
    )

    Import-DscResource -ModuleName PSDscResources
    Import-DscResource -ModuleName xActiveDirectory

    node localhost
    {
        WindowsFeature 'InstallADDomainServicesFeature' {
            Ensure = 'Present'
            Name   = 'AD-Domain-Services'
        }

        WindowsFeature 'RSATADPowerShell' {
            Ensure    = 'Present'
            Name      = 'RSAT-AD-PowerShell'

            DependsOn = '[WindowsFeature]InstallADDomainServicesFeature'
        }

        xWaitForADDomain 'WaitForestAvailability' {
            DomainName           = 'contoso.com'
            DomainUserCredential = $DomainAdministratorCredential
            RetryCount           = 10
            RetryIntervalSec     = 120

            DependsOn            = '[WindowsFeature]RSATADPowerShell'
        }

        xADDomainController 'RODC' {
            DomainName                    = 'svilen.local'
            DomainAdministratorCredential = $DomainAdministratorCredential
            SafemodeAdministratorPassword = $DomainAdministratorCredential
            ReadOnlyReplica               = $true
            SiteName = 'Default-First-Site-Name'
            AllowPasswordReplicationAccountName = 'pvdi.test1','pvdi.test'
            DenyPasswordReplicationAccountName =  'SVC_PVS','TA2SCVMM'
            DependsOn                     = '[xWaitForADDomain]WaitForestAvailability'
        }
    }
}
```
