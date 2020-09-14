# **Milestone 1**
---
### `Accessing the IPMI`
##### Either through RDP, VPN, or physical presence, gain access to Champlain's network.
##### I live at Saint Paul Street, therefore I can access the IPMI through my desktop's web browser at:
##### https://super-ipmi4.cyber.local/
![](https://github.com/benjaminfretz98/SYS480/blob/master/super-ipmi-login.JPG) 
##### Login using the provided username and password.
---
### `Mounting Virtual Media - Updating to ESXi 6.7x`
##### **Login through the Viewportal Web Client to access the shared folder referenced in this step.** 
##### https://viewportal.champlain.edu/portal/webclient/index.html#/launchitems 
##### Once you successfully RDP into a cyber.local box, navigate to the ipmi browser interface and log in like done in the previous step. In the horizontal options menu, select "Virtual Media".
![](https://github.com/benjaminfretz98/SYS480/blob/master/virtual%20media.JPG)
##### Select the option 'CD-ROM Image'. In the section with 4 entry boxes, fill in the necessary host, path, user, and password to enable the mounting of the newer version of ESXi. 
##### _Ensure the .iso extension is on the end of the image you are mounting!_
![](https://github.com/benjaminfretz98/SYS480/blob/master/480-SHAREE.JPG)
##### If all the information you entered is correct, when you press 'Mount', it will ask for a confirmation. If successful, there should be a mounted iso file on Device 1, and 'Mount' will be grayed out as shown below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/mount.JPG)

---
### `Install ESXi 6.7x`
##### To initiate the installation of EXSi 6.7x, navigate to 'Remote Control' in the horizontal options menu, then select 'iKVM/HTML5'.
![](https://github.com/benjaminfretz98/SYS480/blob/master/remote.JPG)
##### Selecting 'iKVM/HTML5' will open a new window in which you can remotely control the EXSi server and access its CLI.
![](https://github.com/benjaminfretz98/SYS480/blob/master/virt.JPG)
##### Reboot the server by selecting 'Power Control' then 'Set Power Reset' in the horizontal menu bar at the top of the window. Additionally, open up the virtual keyboard using the same horizontal menu bar, and be prepared to press F11 to launch the boot menu when prompted during the restart.
![](https://github.com/benjaminfretz98/SYS480/blob/master/reset.JPG)
##### Once successfully reaching the boot menu, you should be able to see a boot device `UEFI: ATEN Virtual CDROM YSOJ`. Highlight it and press Enter.
![](https://github.com/benjaminfretz98/SYS480/blob/master/bootmenu.JPG)
##### The ESXi installer should launch and will take a few minutes to do what it needs to do. 
##### When the server boots up, you will be greeted with `Welcome to the VMware ESXi 6.7.0 Installation` Press `(Enter) Continue` then accept the EULA by pressing `F11` in the virtual keyboard. 
##### A prompt will appear instructing the selection of a Disk to Install or Upgrade. Select the `Micron_1300_MTFD` SSD.
![](https://github.com/benjaminfretz98/SYS480/blob/master/diskinstall.JPG)