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

The xADOrganizational Unit DSC resource will manage OUs within Active Directory.

## Examples

### Example 1

In this example, we add an Active Directory organizational unit to the 'example.com' domain root.

```powershell
configuration CreateADOU
{
    Param(
        [parameter(Mandatory = $true)]
        [System.String]
        $Name,

        [parameter(Mandatory = $true)]
        [System.String]
        $Path,

        [System.Boolean]
        $ProtectedFromAccidentalDeletion = $true,

        [ValidateNotNull()]
        [System.String]
        $Description = ''
    )

    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADOrganizationalUnit ExampleOU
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

