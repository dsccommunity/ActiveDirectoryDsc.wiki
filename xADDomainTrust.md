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

The xADDomainTrust DSC resource will manage Domain Trusts within Active Directory. A trust is a relationship, which you establish between domains, that makes it possible for users in one domain to be authenticated by a domain controller in the other domain.

## Requirements

* Target machine must be running Windows Server 2008 R2 or later.

## Examples

### Example 1

This configuration will create a new one way inbound trust between two
domains.

```powershell
Configuration NewOneWayTrust_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.String]
        $SourceDomain,

        [Parameter(Mandatory = $true)]
        [System.String]
        $TargetDomain,

        [Parameter(Mandatory = $true)]
        [System.Management.Automation.PSCredential]
        $TargetDomainAdminCred
    )

    Import-DscResource -module xActiveDirectory

    node localhost
    {
        xADDomainTrust 'Trust'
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

