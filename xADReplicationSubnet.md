# xADReplicationSubnet

## Parameters

| Parameter | Attribute | DataType | Description | Allowed Values |
| --- | --- | --- | --- | --- |
| **Ensure** | Write | string | Specifies if the AD replication subnet should be added or remove. Default value is 'Present'. { *Present* | Absent }. |Present,  Absent|
| **Name** | Key | string | The name of the AD replication subnet, e.g. 10.0.0.0/24. ||
| **Site** | Required | string | The name of the assigned AD replication site, e.g. Default-First-Site-Name. ||
| **Location** | Write | string | The location for the AD replication site. Default value is empty. ||

## Description

The xADReplicationSubnet DSC resource will manage replication subnets.


