# xADServicePrincipalName

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Write | string | Specifies if the service principal name should be added or remove. Default value is 'Present'. |Present,  Absent|
| **ServicePrincipalName** | Key | string | The full SPN to add or remove, e.g. HOST/LON-DC1. ||
| **Account** | Write | string | The user or computer account to add or remove the SPN, e.b. User1 or LON-DC1$. Default value is ''. If Ensure is set to Present, a value must be specified. ||

## Description

The xADServicePrincipalName DSC resource will manage service principal names. A service principal name (SPN) is a unique identifier of a service instance. SPNs are used by Kerberos authentication to associate a service instance with a service logon account. This allows a client application to request that the service authenticate an account even if the client does not have the account name.


