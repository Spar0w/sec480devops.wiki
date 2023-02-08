## Extracting VM Base Snapshots 
### Setup

* Set a variable to be a VM. For example, dc1. Also make a variable that refrences the snapshot
```powershell
$vm=get-vm -name dc1

$snapshot=get-snapshot -VM $vm -name "base"
```

* Set a variable to refrence the ESXI server and then the datastore
```powershell
$vmhost=get-vmhost -name "192.168.7.19"

$ds=Get-Datastore -name datastore2-super9
```

### Create a Linked Clone to Make a Full
* Create a variable for our linked clone

``` powershell
$linkedName = "{0}.linked" -f $vm.name
```

- Create the Linked Clone
``` powershell
$linkedVM = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```

* Create a full VM from the temporary Linked Clone
```powershell
$newVM = New-VM -name "server.2019.gui.base" -VM $linkedvm -VMHost $vmhost -Datastore $ds
```

- Grab a snapshot

```powershell
$newVM | New-Snapshot -Name "Base"
```

* Remove the Linked Clone
```powershell
Remove-VM $linkedName
```

A script for this can be found here:
[sec480devops/cloner.ps1 at main · Spar0w/sec480devops (github.com)](https://github.com/Spar0w/sec480devops/blob/main/cloner.ps1)