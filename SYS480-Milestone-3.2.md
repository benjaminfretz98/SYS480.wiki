---
# **`Milestone 3.2`**
---
### `Uploading and Mounting the VMware vCenter .ISO`
---
##### The vCenter ISO is located on foster-synology. To reach it, repeat the steps covered in Milestone 1 underneath [the 'Configure Datastores' section](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-1#configure-datastores) and select `VMware-VCSA-all-6.7.0-15976714.iso`
##### Create a folder on datastore2 named `vmware` and save the .iso within it.
##### Once the iso is saved to the datastore, navigate to the xubuntu-wan VM settings and shut it down. Disconnect the CD/ROM, and connect the newly uploaded .iso. Boot up the VM.
---
### `Installing vCenter using the VMware VCSA`
---
##### The newly connected ISO should now sitting on the desktop of the ubuntu machine.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/vsca.JPG)
##### Within a terminal, navigate to its directory and begin the installation process:
`cd /media/bfretz/VMware\ VCSA/vcsa-ui-installer/lin64/`
`./installer`
##### After running `./installer` within the lin64 directory, the vCenter Server Appliance Installer GUI will pop-up. Press `Install`.
##### 1) Introduction: Default `Next`
##### 2) EULA: `I accept the terms of the license agreement / Next`
##### 3) Select deployment type: Default `Next`
##### 4) Appliance deployment target: `ESXi host: super4.cyber.local / Port: 443 (Default) / <root>/<password>`
##### *this should bring up a certificate prompt, hit `Next`*
##### 5) Set up appliance VM: `VM name: vCenter / Set root password: Ch@mpl@1n!20 / Next`
##### 6) Select deployment size: `Deployment size: Tiny / Storage size: Default / Next`
##### 7) Select datastore: `datastore2-super4 / Enable Thin Disk Mode / Next`
##### 8) All options in this step are highlighted below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/finalized.JPG)
##### 9) Ready to complete stage 1: `Finish`
---
##### If all goes well:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/stage2.JPG)
##### 2) Appliance configuration: `Time synchronization mode: Synchronize time with NTP servers / NTP servers: pool.ntp.org / SSH access: Disabled (Default) / Next`
##### 3) SSO configuration - Create a new SSO domain: `SSO domain name: vsphere.local / SSO-username: administrator / SSO-password: Ch@mpl@1n!20 / Next`
##### 4) Configure CEIP: `I didn't join the VMware CEIP either / Next`
##### 5) Ready to complete: `Finish`
---
### `Accessing vSphere`
---
##### When Stage 2 completes, there will be an alert letting you know. For me, a browser popped up already with the address of my newly installed vSphere, but I noticed there was a complaint about browser-os combination not being supported so I downloaded Chrome, then navigated to `https://vcenter.fretz.local`
##### Here I was greeted with a familiar prompt to launch vCenter using either HTML5 or Flex (Flex is depreciated). I've always used HTML5. After getting redirected to a login page, enter `Username: administrator@vsphere.local / Password: Ch@mpl@1n!20 to login.
---
### `Adding a Datacenter`
---
##### Once inside the vSphere Client, right click `vcenter.fretz.local` located in the leftmost column in the window. Select `New Datacenter...` and name it `480-fretz`
##### Right click on the newly created `480-fretz` and select `Add Host...`
##### 1) Hostname or IP address: `super4.cyber.local`
##### 2) Enter in the Credentials used to login to `https://super4.cyber.local` - **Accept the Security Alert**
##### 3) Host summary: `Next`
##### 4) Assign License: `Next`
##### 5) Lockdown mode: `Next`
##### 6) VM location: `Next`
##### 7) Ready to complete: `Finish`
---
##### This is the end of Milestone 3.2
---