# xADDomainTrust

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Write | String | Should this resource be present or absent |Present, Absent|
| **TargetDomainAdministratorCredential** | Required | PSCredential | Credentials to authenticate to the target domain ||
| **TargetDomainName** | Key | String | Name of the AD domain that is being trusted ||
| **TrustType** | Required | String | Type of trust |External, Forest|
| **TrustDirection** | Required | String | Direction of trust |Bidirectional, Inbound, Outbound|
| **SourceDomainName** | Key | String | Name of the AD domain that is requesting the trust ||

## Description

## Examples

### Example 1

This configuration will create a new one way inbound trust between two
domains.

```powershell
Configuration NewOneWayTrust_Config
{
    param
    (
        [Parameter(Mandatory)]
        [String]$SourceDomain,
        [Parameter(Mandatory)]
        [String]$TargetDomain,
        [Parameter(Mandatory)]
        [PSCredential]$TargetDomainAdminCred
    )

    Import-DscResource -module xActiveDirectory
    Node $AllNodes.NodeName
    {
        xADDomainTrust trust
        {
            Ensure                              = 'Present'
            SourceDomainName                    = $SourceDomain
            TargetDomainName                    = $TargetDomain
            TargetDomainAdministratorCredential = $TargetDomainAdminCred
            TrustDirection                      = 'Inbound'
            TrustType                           = 'External'
        }
    }
}
```

