---
# **`Milestone 4.2`**
---
### `Install PowerShell on Ubuntu`
---
##### Using the commands shown in the following screenshot, snap install PowerShell to the Xubuntu box.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/powershell.JPG)
---
### `Install and Configure PowerCLI on Ubuntu`
---
##### Once inside of PowerShell using `pwsh` in the ubuntu terminal, type the commands shown in the following screenshot. The first command installs PowerCLI and the second command verifies the installation was successful.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/powershell2.JPG)
##### The next thing to do is use the PowerCLI command to ignore the Invalid Certificate, as there is not CA on this environment. Additionally, run the command to deny participation in the VMWare reporting mechanism. Both commands are shown in the following screenshot.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/powershell3.JPG)
##### If everything was configured correctly, typing the command `Connect-VIServer -Server vcenter.fretz.local` will connect you to the vSphere server, and after logging in with the proper credentials `administrator@vsphere.local:<password>`, you should be able to use `Get-VM` to list all the VMs currently on vCenter. (shown in the screenshot below)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/powercli1.JPG)

---