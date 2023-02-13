## Creating a Powershell Module

Powershell modules are practially just normal powershell files except you can import functions from it like so:

```powershell
Import-Module -Name [MODULE PATH] -Force
```

The `-Force` parameter implies that the module should be updated if modified. This is important during development and testing as without it, it will not load your edits/modifications. 


You also need export the functions that you create. You can do that like so:
```powershell
Export-ModuleMember -Funciton *
```
The above will export all functions in the module which is efficient, but may not be wanted. You can replace the `*` with a function name which will only export that one function.