# xADUser

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DomainName** | Key | String | Name of the domain where the user account is located (only used if password is managed) ||
| **UserName** | Key | String | Specifies the Security Account Manager (SAM) account name of the user (ldapDisplayName 'sAMAccountName') ||
| **Password** | Write | PSCredential | Specifies a new password value for the account ||
| **Ensure** | Write | String | Specifies whether the user account is created or deleted |Present,  Absent|
| **CommonName** | Write | String | Specifies the common nane assigned to the user account (ldapDisplayName 'cn') ||
| **UserPrincipalName** | Write | String | Specifies the UPN assigned to the user account (ldapDisplayName 'userPrincipalName') ||
| **DisplayName** | Write | String | Specifies the display name of the object (ldapDisplayName 'displayName') ||
| **Path** | Write | String | Specifies the X.500 path of the Organizational Unit (OU) or container where the new object is created ||
| **GivenName** | Write | String | Specifies the user's given name (ldapDisplayName 'givenName') ||
| **Initials** | Write | String | Specifies the initials that represent part of a user's name (ldapDisplayName 'initials') ||
| **Surname** | Write | String | Specifies the user's last name or surname (ldapDisplayName 'sn') ||
| **Description** | Write | String | Specifies a description of the object (ldapDisplayName 'description') ||
| **StreetAddress** | Write | String | Specifies the user's street address (ldapDisplayName 'streetAddress') ||
| **POBox** | Write | String | Specifies the user's post office box number (ldapDisplayName 'postOfficeBox') ||
| **City** | Write | String | Specifies the user's town or city (ldapDisplayName 'l') ||
| **State** | Write | String | Specifies the user's or Organizational Unit's state or province (ldapDisplayName 'st') ||
| **PostalCode** | Write | String | Specifies the user's postal code or zip code (ldapDisplayName 'postalCode') ||
| **Country** | Write | String | Specifies the country or region code for the user's language of choice (ldapDisplayName 'c') ||
| **Department** | Write | String | Specifies the user's department (ldapDisplayName 'department') ||
| **Division** | Write | String | Specifies the user's division (ldapDisplayName 'division') ||
| **Company** | Write | String | Specifies the user's company (ldapDisplayName 'company') ||
| **Office** | Write | String | Specifies the location of the user's office or place of business (ldapDisplayName 'physicalDeliveryOfficeName') ||
| **JobTitle** | Write | String | Specifies the user's title (ldapDisplayName 'title') ||
| **EmailAddress** | Write | String | Specifies the user's e-mail address (ldapDisplayName 'mail') ||
| **EmployeeID** | Write | String | Specifies the user's employee ID (ldapDisplayName 'employeeID') ||
| **EmployeeNumber** | Write | String | Specifies the user's employee number (ldapDisplayName 'employeeNumber') ||
| **HomeDirectory** | Write | String | Specifies a user's home directory path (ldapDisplayName 'homeDirectory') ||
| **HomeDrive** | Write | String | Specifies a drive that is associated with the UNC path defined by the HomeDirectory property (ldapDisplayName 'homeDrive') ||
| **HomePage** | Write | String | Specifies the URL of the home page of the object (ldapDisplayName 'wWWHomePage') ||
| **ProfilePath** | Write | String | Specifies a path to the user's profile (ldapDisplayName 'profilePath') ||
| **LogonScript** | Write | String | Specifies a path to the user's log on script (ldapDisplayName 'scriptPath') ||
| **Notes** | Write | String | Specifies the notes attached to the user's accoutn (ldapDisplayName 'info') ||
| **OfficePhone** | Write | String | Specifies the user's office telephone number (ldapDisplayName 'telephoneNumber') ||
| **MobilePhone** | Write | String | Specifies the user's mobile phone number (ldapDisplayName 'mobile') ||
| **Fax** | Write | String | Specifies the user's fax phone number (ldapDisplayName 'facsimileTelephoneNumber') ||
| **HomePhone** | Write | String | Specifies the user's home telephone number (ldapDisplayName 'homePhone') ||
| **Pager** | Write | String | Specifies the user's pager number (ldapDisplayName 'pager') ||
| **IPPhone** | Write | String | Specifies the user's IP telephony phone number (ldapDisplayName 'ipPhone') ||
| **Manager** | Write | String | Specifies the user's manager specified as a Distinguished Name (ldapDisplayName 'manager') ||
| **Enabled** | Write | Boolean | Specifies if the account is enabled (default True) ||
| **CannotChangePassword** | Write | Boolean | Specifies whether the account password can be changed ||
| **ChangePasswordAtLogon** | Write | Boolean | Specifies whether the account password must be changed during the next logon attempt. This cannot be set to true if the PasswordNeverExpires property is also set to true ||
| **PasswordNeverExpires** | Write | Boolean | Specifies whether the password of an account can expire ||
| **DomainController** | Write | String | Specifies the Active Directory Domain Services instance to use to perform the task. ||
| **DomainAdministratorCredential** | Write | PSCredential | Specifies the user account credentials to use to perform this task ||
| **PasswordAuthentication** | Write | String | Specifies the authentication context type used when testing passwords |Default, Negotiate|
| **PasswordNeverResets** | Write | Boolean | Specifies whether existing user's password should be reset (default $false) ||
| **TrustedForDelegation** | Write | Boolean | Specifies whether an account is trusted for Kerberos delegation (default $false) ||
| **RestoreFromRecycleBin** | Write | Boolean | Try to restore the user object from the recycle bin before creating a new one. ||
| **ServicePrincipalNames** | Write | String[] | Specifies the service principal names for the user account. ||
| **DistinguishedName** | Read | String | Returns the X.500 path of the object ||

## Description

## Examples

### Example 1

This configuration will create a user with a managed password.
This might be used to manage the lifecycle of a service account.

```powershell
Configuration CreateUserAndManagePassword_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $Password
    )

    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADUser Contoso\ExampleUser
        {
            Ensure     = 'Present'
            UserName   = "ExampleUser"
            Password   = $Password
            DomainName = "contoso.com"
            Path       = "CN=Users,DC=contoso,DC=com"
        }
    }
}
```

### Example 2

This configuration will create a user with a password and then ignore
when the password has changed. This might be used with a traditional
user account where a managed password is not desired.

```powershell
Configuration CreateUserAndIgnorePasswordChanges_Config
{
    param
    (
        [Parameter(Mandatory = $true)]
        [ValidateNotNullOrEmpty()]
        [System.Management.Automation.PSCredential]
        $Password
    )

    Import-DscResource -Module xActiveDirectory

    Node $AllNodes.NodeName
    {
        xADUser Contoso\ExampleUser
        {
            Ensure              = 'Present'
            UserName            = "ExampleUser"
            Password            = $Password
            PasswordNeverResets = $true
            DomainName          = "contoso.com"
            Path                = "CN=Users,DC=contoso,DC=com"
        }
    }
}
```

