# xADServicePrincipalName

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Write | string | Specifies if the service principal name should be added or remove. Default value is 'Present'. { *Present* | Absent }. |Present,  Absent|
| **ServicePrincipalName** | Key | string | The full SPN to add or remove, e.g. HOST/LON-DC1. ||
| **Account** | Write | string | The user or computer account to add or remove the SPN, e.b. User1 or LON-DC1$. Default value is ''. If Ensure is set to Present, a value must be specified. ||

## Description

The xADServicePrincipalName DSC resource will manage service principal names.


