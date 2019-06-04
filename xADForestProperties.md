# xADForestProperties

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Credential** | Write | PSCredential | Specifies the user account credentials to use to perform this task. ||
| **ForestName** | Key | String | Specifies the target Active Directory forest for the change. ||
| **ServicePrincipalNameSuffix** | Write | String[] | Specifies the Service Principal Name (SPN) Suffix(es) to be explicitly defined in the forest and replace existing SPNs. Cannot be used with ServicePrincipalNameSuffixToAdd or ServicePrincipalNameSuffixToRemove. ||
| **ServicePrincipalNameSuffixToAdd** | Write | String[] | Specifies the Service Principal Name (SPN) Suffix(es) to be added to the forest. Cannot be used with ServicePrincipalNameSuffix. ||
| **ServicePrincipalNameSuffixToRemove** | Write | String[] | Specifies the Service Principal Name (SPN) Suffix(es) to be removed from the forest. Cannot be used with ServicePrincipalNameSuffix. ||
| **UserPrincipalNameSuffix** | Write | String[] | Specifies the User Principal Name (UPN) Suffix(es) to be explicitly defined in the forest and replace existing UPNs. Cannot be used with UserPrincipalNameSuffixToAdd or UserPrincipalNameSuffixToRemove. ||
| **UserPrincipalNameSuffixToAdd** | Write | String[] | Specifies the User Principal Name (UPN) Suffix(es) to be added to the forest. Cannot be used with UserPrincipalNameSuffix. ||
| **UserPrincipalNameSuffixToRemove** | Write | String[] | Specifies the User Principal Name (UPN) Suffix(es) to be removed from the forest. Cannot be used with UserPrincipalNameSuffix. ||

## Description

The xADForestProperties DSC resource will manage User Principal Name (UPN) suffixes and Service Principal Name (SPN) suffixes in a forest.

## Examples

### Example 1

This example manages the Service and User Principal name suffixes in the Consto.com
forest by replacing any existing suffixes with the ones specified in the configuration.

```powershell
configuration ReplaceForestProperties
{
    Param
    (
        [parameter(Mandatory = $true)]
        [System.String]
        $TargetName,

        [parameter(Mandatory = $true)]
        [System.String]
        $ForestName,

        [parameter(Mandatory = $true)]
        [String[]]
        $UserPrincipalNameSuffix,

        [parameter(Mandatory = $true)]
        [String[]]
        $ServicePrincipalNameSuffix
    )

    Import-DscResource -ModuleName xActiveDirectory

    node $TargetName
    {
        xADForestProperties $ForestName
        {
            ForestName                 = $ForestName
            UserPrincipalNameSuffix    = $UserPrincipalNameSuffix
            ServicePrincipalNameSuffix = $ServicePrincipalNameSuffix
        }
    }
}

$parameters = @{
    TargetName                 = 'dc.contoso.com'
    ForestName                 = 'contoso.com'
    UserPrincipalNameSuffix    = 'fabrikam.com', 'industry.com'
    ServicePrincipalNameSuffix = 'corporate.com'
    OutputPath                 = 'c:\output'
}
```

### Example 2

This example manages the Service and User Principal name suffixes in the Consto.com
forest by adding and removing the desired suffixes.  This will not overwrite existing
suffixes in the forest.

```powershell
configuration AddRemoveForestProperties
{
    Import-DscResource -ModuleName xActiveDirectory

    node localhost
    {
        xADForestProperties ContosoProperties
        {
            ForestName                         = 'contoso.com'
            ServicePrincipalNameSuffixToAdd    = 'test.net'
            ServicePrincipalNameSuffixToRemove = 'test.com'
            UserPrincipalNameSuffixToAdd       = 'cloudapp.net', 'fabrikam.com'
            UserPrincipalNameSuffixToRemove    = 'pester.net'
        }
    }
}
```

