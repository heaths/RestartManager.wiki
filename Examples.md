Besides the simple examples provided in cmdlets' help documentation, here are a few ideas of what you can do with this module.

## What processes are using files?

The Windows Restart Manager is an effective and simple way to determine what processes are using given files. You don't have to take action on those processes using the Restart Manager and can simply stop the session.

```powershell
Start-RestartManagerSession
dir 'C:\Program Files (x86)\MyApp' -Filter *.dll -Recurse | Register-RestartManagerSession
Get-RestartManagerProcess | Get-Process # Omit Get-Process for Restart Manager-specific process information
Stop-RestartManagerSession
```