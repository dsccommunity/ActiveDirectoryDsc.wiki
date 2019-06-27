# Welcome to the xActiveDirectory wiki

<sup>*xActiveDirectory release v3.0.0.0*</sup>

Here you will find all the information you need to make use of the xActiveDirectory
DSC resources in the latest release (the code that is part of the master branch). This includes details of the resources that are available, current capabilities and known issues, and information to help plan a DSC based implementation of xActiveDirectory.

Please leave comments, feature requests, and bug reports in then
[issues section](../issues) for this module.

_This wiki is currently updated manually by a maintainer (using automatically generated documentation by the CI pipeline), so there can be some delay before this wiki is updated for the latest release._

## Getting started

To get started download xActiveDirectory from the [PowerShell Gallery](http://www.powershellgallery.com/packages/xActiveDirectory/)
and then unzip it to one of your PowerShell modules folders
(such as $env:ProgramFiles\WindowsPowerShell\Modules).

To install from the PowerShell gallery using PowerShellGet (in PowerShell 5.0)
run the following command:

```powershell
Find-Module -Name xActiveDirectory -Repository PSGallery | Install-Module
```

To confirm installation, run the below command and ensure you see the xActiveDirectory
DSC resources available:

```powershell
Get-DscResource -Module xActiveDirectory
```
