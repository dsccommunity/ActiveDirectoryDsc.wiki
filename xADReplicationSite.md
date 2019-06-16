# xADReplicationSite

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Write | String | Specifies if the AD replication site should be added or remove. Default value is 'Present'. { *Present* | Absent }. |Present,  Absent|
| **Name** | Key | String | Specifies the name of the AD replication site. ||
| **RenameDefaultFirstSiteName** | Write | Boolean | Specify if the Default-First-Site-Name should be renamed, if it exists. Dafult value is 'false'. ||

## Description

## Examples

### Example 1

This configuration will create an Active Directory replication site
called 'Seattle'.

```powershell
Configuration CreateADReplicationSite_Config
{
    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADReplicationSite 'SeattleSite'
        {
            Ensure = 'Present'
            Name   = 'Seattle'
        }
    }
}
```

### Example 2

This configuration will create an Active Directory replication site called
'Seattle'. If the 'Default-First-Site-Name' site exists, it will rename
this site instead of create a new one.

```powershell
Configuration CreateADReplicationSiteRenameDefault_Config
{
    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADReplicationSite 'SeattleSite'
        {
            Ensure                     = 'Present'
            Name                       = 'Seattle'
            RenameDefaultFirstSiteName = $true
        }
    }
}
```

### Example 3

This configuration will remove the Active Directory replication site
called 'Cupertino'.

```powershell
Configuration RemoveADReplicationSite_Config
{
    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADReplicationSite 'CupertinoSite'
        {
            Ensure = 'Absent'
            Name   = 'Cupertino'
        }
    }
}
```

