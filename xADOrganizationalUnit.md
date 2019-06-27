# xADOrganizationalUnit

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Name** | Key | string | The name of OU ||
| **Path** | Key | string | Specifies the X500 path of the OU or container where the new object is created ||
| **Ensure** | Write | string |  |Present,  Absent|
| **Credential** | Write | PSCredential | The credential to be used to perform the operation on Active Directory ||
| **ProtectedFromAccidentalDeletion** | Write | boolean | Defaults to True ||
| **Description** | Write | string | The description of the OU ||
| **RestoreFromRecycleBin** | Write | Boolean | Try to restore the organizational unit from the recycle bin before creating a new one. ||

## Description

The xADOrganizational Unit DSC resource will manage Organizational Units (OUs) within Active Directory. An OU is a subdivision within an Active Directory into which you can place users, groups, computers, and other organizational units.

## Requirements

* Target machine must be running Windows Server 2008 R2 or later.

## Examples

### Example 1

This configuration will add an Active Directory organizational unit to the
domain.

```powershell
Configuration CreateADOU_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [System.String]
        $Name,

        [Parameter(Mandatory = $true)]
        [System.String]
        $Path,

        [Parameter()]
        [System.Boolean]
        $ProtectedFromAccidentalDeletion = $true,

        [Parameter()]
        [ValidateNotNull()]
        [System.String]
        $Description = ''
    )

    Import-DscResource -Module xActiveDirectory

    Node localhost
    {
        xADOrganizationalUnit 'ExampleOU'
        {
            Name                            = $Name
            Path                            = $Path
            ProtectedFromAccidentalDeletion = $ProtectedFromAccidentalDeletion
            Description                     = $Description
            Ensure                          = 'Present'
        }
    }
}
```

