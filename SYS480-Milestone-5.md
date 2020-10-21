---
# **`Milestone 5`**
---
### `Set up SSO for AD user on vSphere`
---
##### Start by clocking `Menu` in the upper navigation bar, then select `Single Sign On > Configuration` in the left-hand menu column.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/zeroday.JPG)
##### The next step is to join the box to the AD domain. To do this select `Active Directory Domain` then `Join AD`. 
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/joinad.JPG)
##### You will be prompted to enter in the Domain, Username and Password. Once this is complete - you will need to restart vcenter for this change to apply. To reboot it, you need to login to vSphere through accessing the web interface through a different port - shown in the screenshot below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/reboot.JPG)
##### Once logged in using the same credentials, you are given a different interface. In the top righthand side, there is an `Actions` pane, in which is the option to reboot the box.
---
##### Once this reboot is complete, navigate back to `Single Sign On > Configuration`, but select `Identity Sources` then `Add Identity Source`. Select the default `Active Directory (Windows Integrated Authentication)` and the domain should already be filled in. Make sure you `Use machine account` and click `Add`. Finally, select the circle to the left of the newly added Identity Source and select `Set as Default`.  
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/identity.JPG)
##### The next thing to do is select `Single Sign On > Users and Groups`. Navigate to `Groups` and find `Administrator` and select it. Add members from `FRETZ.LOCAL` (*NOT* vsphere.local). Type in `Domain Admins` and click `Save`.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/dadmin.JPG)
##### To confirm that it works properly, log out and log back in using the Domain Admin account. This should succeed.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/bfret.JPG)