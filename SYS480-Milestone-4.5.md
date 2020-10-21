---
# **`Milestone 4.5`**
---
### `Add Options 66 and 67 to the DHCP manager on DC`
---
##### This is imperative for things to work properly later on:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/6667populated.JPG)

---
### `Create a xUbuntu linked clone and begin prepping for FOG image creation`
---
##### The first step of this is to create a linked clone of the xubuntu server. Do this using the same strategy used to initially create the linked clones which we turned into the Base VMs. Here is a screenshot depicting my process of adding this linked clone:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/fogcapture.JPG)

##### Once the VM has been created, navigate to the VM settings in vSphere and change:
* Network adapter 1 `480-WAN`
* Force BIOS setup `[X] During the next boot, force entry into the BIOS setup screen`
##### DO NOT turn the VM on once these settings have been set, rather switch focus to the Fog server
---
### `Creating an image on the FOG server`
---
##### Traverse to the FOG server at `https://fog/fog/management` - login with `fog:<password>`
##### Click on the `Image Management` icon in the navigation bar, then select `Create New Image`, and use the following settings highlighted in the screenshot below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/fog2.JPG)
##### Create the Image, then click `List All Images`, where you can see the newly created but empty ubuntu image.
---
### `Boot up and begin configuring xubuntu-fog-capture-target`
---
##### When the VM boots into BIOS - traverse to the `Boot` options and move the `Network boot from VMware VMXNET3` to the top of the list using `CTRL +` then applying options with `[F10]`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/fogcap1.JPG)
##### Once the box boots to the `Host is NOT registered!` screen, select `Quick Registration and Inventory` before the box automatically boots up fully.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/reg.JPG)
##### Selecting this option will cause the box to reboot - quickly turn the machine off once it boots back up.
##### Go back to the VM settings and reselect the option to `Force BIOS setup`
---
##### Back on FOG, navigate to `Hosts` then `List All Hosts`. If done correctly, there should be a host showing up. Select on the host and change the `Host Image` to `xubuntu.20.04-f20 - (1)`
##### In the horizontal menu - navigate to `Tasks` then `List All Hosts` in the "Main Menu" pane. 
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/tasks.JPG)
##### Underneath 'Tasking', select the bright orange UP ARROW symbol to start a Capture
##### Navigate to `Active Tasks` and the screen looks like the image below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/tasks2.JPG)
---
##### Go back to vSphere now and check one last time that the `xubuntu-fog-capture-target` is set to boot to BIOS on startup.
##### Turn on the VM
##### What should happen is the MAC address associated with the VM is associated in FOG and it should catch the DHCP request when the VM boots up and the FOG should capture the image of the box
##### Navigate to the `Boot` tab again and make sure the boot option is still set to `Network boot from VMware VMXNET3`(it should be already). Press `[F10]` to boot the box up, and FOG should start imaging this box.
---
### `Deploy the newly captured FOG image to a new VM with no OS installed on it directly`
---
##### First step is to create a new Virtual Machine on `480-fretz`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/newimage1.JPG)
##### The following important settings are specified below:
* 2 Select a name and folder `xubuntu-fog-deploy` and `480-fretz`
* 3 Select a compute resource `super4.cyber.local`
* 4 Select storage `datastore2-super4`
* 5 Select compatibility `ESXi 6.5 and later`
* 6 Select a guest OS `Linux` and `Ubuntu Linux (64-bit)`
* 7 Customize hardware `Memory: 2GB` and `New Network: 480-WAN`
* 8 Ready to complete
##### Once the VM has been created, navigate to the settings and once again select the option to force boot into BIOS on startup, and additionally make sure it is on `480-WAN`.
##### Boot it up. Make sure it does not fully boot - catch it at the FOG Project menu like in previous steps, and select `Deploy Image`.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/deploy2.JPG)
##### Once this option is selected, enter in the `username:fog` and the `password:<password>` and wait for the system to deploy.
##### Once the system is fully deployed, login using the credentials and open a command prompt. The box should be able to ping google.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/successping.JPG)

---
### `Milestone 4.5 Deliverable - FOG Capture of CentOS7`
---
##### Repeat the entire process laid out throughout this page (other than more DHCP Options)
##### The only differences between the creation of this FOG image and the previous FOG image is everything relating to xubuntu in the instructions above should now be replaced with the respective centos7 names/files/os settings.

---


