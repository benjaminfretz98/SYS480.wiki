# Milestone 1
---
## Accessing the IPMI
##### Either through RDP, VPN, or physical presence, gain access to Champlain's network.
##### I live at Saint Paul Street, therefore I can access the IPMI through my desktop's web browser at 
##### https://super-ipmi4.cyber.local/

![](https://github.com/benjaminfretz98/SYS480/blob/master/super-ipmi-login.JPG) 
##### Login using the provided username and password.
---
## Mounting Virtual Media - Updating ESXi
##### **Login through the Viewportal Web Client to access the shared folder referenced in this step.** 
##### https://viewportal.champlain.edu/portal/webclient/index.html#/launchitems 

##### Once successfully logged in, navigate to the "Virtual Media" tab in the horizontal options menu.
![](https://github.com/benjaminfretz98/SYS480/blob/master/virtual%20media.JPG)
##### Select the option "CD-ROM Image". In the section with 4 entry boxes, fill in the necessary host, path, user, and password to enable the mounting of the newer version of ESXi.
![](https://github.com/benjaminfretz98/SYS480/blob/master/480-SHAREE.JPG)

##### If all the information you entered is correct, when you press 'Mount', it will ask for a confirmation. If successful, there should be a mounted iso file on Device 1, and 'Mount' will be grayed out, shown below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/mount.JPG)
 