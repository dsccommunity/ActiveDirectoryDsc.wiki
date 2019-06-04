# xADReplicationSiteLink

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | String | Specifies the name of the site link ||
| **Cost** | Write | Sint32 | Specifies the cost to be placed on the site link ||
| **Description** | Write | String | This parameter sets the value of the Description property for the object ||
| **ReplicationFrequencyInMinutes** | Write | Sint32 | Species the frequency (in minutes) for which replication will occur where this site link is in use between sites ||
| **SitesIncluded** | Write | String[] | Specifies the list of sites included in the site link ||
| **SitesExcluded** | Write | String[] | Specifies the list of sites to exclude from the site link ||
| **Ensure** | Write | String | Specifies if the site link is created or deleted |Present, Absent|

## Description

## Examples

### Example 1

In this example we will create an AD Replication Site Link.

```powershell
configuration CreateReplicationSiteLink
{
    Import-DscResource -Module xActiveDirectory

    Node localhost
    {
        xADReplicationSiteLink HQSiteLink
        {
            Name                          = 'HQSiteLInk'
            SitesIncluded                 = @('site1', 'site2')
            Cost                          = 100
            ReplicationFrequencyInMinutes = 15
            Ensure                        = 'Present'
        }
    }
}
```

### Example 2

In this example we will modify an existing AD Replication Site Link.

```powershell
configuration ModifyExistingReplicationSiteLink
{
    Import-DscResource -Module xActiveDirectory

    Node localhost
    {
        xADReplicationSiteLink HQSiteLink
        {
            Name                          = 'HQSiteLInk'
            SitesIncluded                 = 'site1'
            SitesExcluded                 = 'site2'
            Cost                          = 100
            ReplicationFrequencyInMinutes = 20
            Ensure                        = 'Present'
        }
    }
}
```

