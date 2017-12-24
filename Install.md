You can install this module easily using the following alternative methods.

## PowerShell Package Manager

Using [PowerShellGet](http://go.microsoft.com/fwlink/?LinkID=760387) is the easiest way to install and update the module for the current user or for all users (administrative privileges required in the latter case). PowerShellGet is included with [Windows Management Framework 5.0](http://go.microsoft.com/fwlink/?LinkId=398175), which is itself included with Windows 10 and available downlevel as a [Windows Installer package (MSI)](http://go.microsoft.com/fwlink/?LinkID=746217).

> _Note:_ If you already have PowerShell 5.0 or PowerShell Core installed you should update [PowerShellGet](https://docs.microsoft.com/powershell/gallery/psget/get_psget_module) to take advantage of new features such as discovering and installing prereleases.

First make sure you have the NuGet provider installed. This only needs to be done once, so if you have already used PowerShellGet to install modules you likely do not need to do this again.

```powershell
# Elevation required
Install-PackageProvider NuGet -Force
```

Once you do that, you can install the [latest release](https://www.powershellgallery.com/packages/RestartManager).

```powershell
# For the current user; no elevation required
Install-Module RestartManager -Scope CurrentUser -Force

# Or for all users; elevation required
# Install-Module RestartManager -Force
```

You can update the module anytime using `Update-Module`.

## Manual Extraction

You can also download a ZIP archive from the [Releases](https://github.com/heaths/RestartManager/releases) and extract files to anywhere you want. Extracting the files in a subdirectory of your existing `$env:PSModulePath` makes the module immediately available and will allow the module to be loaded automatically when you call any of its cmdlets.