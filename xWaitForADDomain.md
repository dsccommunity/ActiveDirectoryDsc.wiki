# xWaitForADDomain

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **DomainName** | Key | String | The name of the AD Domain to wait for. ||
| **DomainUserCredential** | Write | PSCredential | The user account credentials to use to perform this task. ||
| **RetryIntervalSec** | Write | uint64 | The interval in seconds between retry attempts. ||
| **RetryCount** | Write | uint32 | The number of retries before failing. ||
| **RebootRetryCount** | Write | uint32 | The number of times to reboot after failing and then restart retrying. ||

## Description

The xWaitForADDomain resource is used to wait for Active Directory to become available.

## Requirements

* Target machine must be running Windows Server 2008 R2 or later.

## Examples

### Example 1

This configuration will wait for an AD Domain to respond before returning.

```powershell
Configuration WaitForADDomain_Config
{
    Import-DscResource -Module xActiveDirectory

    Node localhost
    {
        xWaitForADDomain 'contoso.com'
        {
            DomainName           = 'contoso.com'
            RetryIntervalSec     = 60
            RetryCount           = 10
            RebootRetryCount     = 1
        }
    }
}
```

