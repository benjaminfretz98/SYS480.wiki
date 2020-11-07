---
# **`Milestone 6`**
---
### `Overview`
---
##### This week was full of writing functions to complete various tasks, increasing efficiency with virtual machine deployment and configuration. I am not going to write a step-by-step 'tutorial' as the final products are the scripts and configuration files themselves.
---
### 'Cloner.ps1'
### [Link to Cloner.ps1](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/cloner.ps1)
---
##### Cloner.ps1 was created last week as 'order66.ps1' but I renamed it and reworked many parts of this script throughout the week. The script's original purpose was to expedite the process of VM deployment through the use of menus/interactive choices. This week we added the functionality to intake a configuration file - populating many of the necessary variables to increase efficiency of VM deployment.
---
### 'Utility.ps1'
### [Link to Utility](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1)
---
##### This script is where I really think I learned a lot this week. I began writing the entire script in similar fashion to the menu-based cloner script I had initially written, but after realizing how tedious and time consuming all of that error handling and if else statement generation would be, I restarted my script as you intended us to write it. This script contains many useful functions which can be independently called and filled with parameters. I had not used this functionality in PowerShell before, and it has opened my eyes to so many new possibilities with PowerShell.
---
### `Configuration Commands (that went into the above scripts)`
---
##### Create a new Virtual Switch and assign it a Port Group
`$vsn = "<new virtual network name>"` \
`$esxi_host = Get-VMHost -Name <vsphere.hostname.local>` \
`$vswitch = New-VirtualSwitch -vmhost $exsi_host -Name $vsn` \
`New-VirtualPortGroup -VirtualSwitch $vswitch -Name $vsn` 

##### To populate variable with vSphere network adapter object
`$vmname = "fw-blue4"` \
`$vm = Get-VM -Name $vmname` \
`$interfaces = $vm | Get-NetworkAdapter`
##### Delete an interface with:
`$interfaces[X] | Remove-NetworkAdapter` (X being the number corresponding the the location in the array to delete (which adapter)
##### Add / Change adapter
`$netname = "Blue4-LAN"` \
`$interfaces[X] | Set-NetworkAdapter -NetworkName $netname -confirm:$false`

##### Grab the 1st IP address of a booted machine (if Windows machine it NEEDS VMware Tools)
`$vmname = "fw-blue4"` \
`$vm = Get-VM -Name $vmname` \
`Write-Host $vm.Guest.IPAddress[0] hostname=$vm` 


