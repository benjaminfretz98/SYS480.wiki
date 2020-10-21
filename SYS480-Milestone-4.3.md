---
# **`Milestone 4.3`**
---
### `Create a Base VMs Folder inside the vSphere Client`
---
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/newtemplate.JPG) 
##### Name this folder `BASE-VMS`
---
### `Create a CentOS Base VM`
---
##### If no longer connected to the vcenter server, reconnect using the same command: `Connect-VIServer -Server vcenter.fretz.local`
##### Once connected, the plan is to create a linked clone of the centos7 vm and place that clone within the newly created BASE-VMS folder.
##### Run the following commands (also shown in the screenshot below) to set all the necessary powershell variables then complete the creation of the CentOS linked clone:
`$basevm = Get-VM -Name "centos7.2003"` \
`$snapshot = Get-Snapshot -VM $basevm -Name "Base"` \
`$vmhost = Get-VMHost -Name super4.cyber.local` \
`$dstore = Get-Datastore -Name datastore2-super4` \
`$folder = Get-Folder -Name "BASE-VMS"`

##### Once all the necessary variables are populated, run the PowerCLI command to create the VM. 
`$newvm = New-VM -Name "centos.7.base.f20.linked" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder`
##### Below is a screenshot depicting the process:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/powercli2.JPG)
---
##### If everything was done correctly so far, under the BASE-VMS folder in vSphere you should see the newly entry in BASE-VMS.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/linkedclone1.JPG)
##### As is, this linked clone will not function, and further configuration is necessary.
---
### `Proper configuration to create an Unlinked Clone from the Linked Clone`
---
##### Navigate to the newly created VM within the BASE-VMS folder - right click it and select `Clone to Virtual Machine`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/linkedclone2.JPG)
##### Refer to the following images for specific configuration settings:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/clone1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/clone2.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/clone3.JPG)
##### Once the highlighted options have been specified, continue with `Next` then `Finish` This will create a cloned unlinked CentOS VM.
##### Continuing forward, the next step is to take a snapshot of the newly created UNLINKED CentOS VM and call it `Base`. This is important so if by accident this clone is launched into the running OS, it can be reverted back to the original pristine clone so children VM based off of this are not ruined.
##### The final step in the process for this VM is to delete the no-longer necessary `centos.7.base.f20.linked` clone.
---
### `Repeat the process of creating a Linked then an Unlinked Clone with:`
* VyOS 1.3
* Windows Server 2019 GUI
* xUbuntu 20.04
##### Special Notes: It is only necessary to change the variables of `$basevm` as well as `$snapshot` to their respective file. All the other variables are the same throughout the creation of the different clones. Additionally, the `-Name` flag in the `$newvm` command needs to be changed accordingly.
##### Once complete with the other three VM cloning processes, the BASE-VMS folder looks like the screenshot below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/basevms.JPG)
---



