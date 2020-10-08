---
# **`Milestone 4.5`**
---
### `Add Options 66 and 67 to the DHCP manager on DC`
---
##### This is imperative for things to work properly later on:
![](https://github.com/benjaminfretz98/SYS480/blob/master/6667populated.JPG)

---
### `Create a xUbuntu linked clone and begin prepping for FOG image creation`
---
##### The first step of this is to create a linked clone of the xubuntu server. Do this using the same strategy used to initially create the linked clones which we turned into the Base VMs. Here is a screenshot depicting my process of adding this linked clone:
![](https://github.com/benjaminfretz98/SYS480/blob/master/fogcapture.JPG)

##### Once the VM has been created, navigate to the VM settings in vSphere and change:
* Network adapter 1 `480-WAN`
* Force BIOS setup `[X] During the next boot, force entry into the BIOS setup screen`
##### DO NOT turn the VM on once these settings have been set, rather switch focus to the Fog server
---
### `Creating an image on the FOG server`
---
##### Traverse to the FOG server at `https://fog/fog/management` - login with `fog:<password>`
##### Click on the `Image Management` icon in the navigation bar, then select `Create New Image`, and use the following settings highlighted in the screenshot below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/fog2.JPG)
##### Create the Image, then click `List All Images`, where you can see the newly created but empty ubuntu image.
