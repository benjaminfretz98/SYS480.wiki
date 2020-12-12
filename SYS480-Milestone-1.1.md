---
# **`Milestone 1`**
---
### `Accessing the IPMI`
---
##### Either through RDP, VPN, or physical presence, gain access to Champlain's network.
##### I live at Saint Paul Street, therefore I can access the IPMI through my desktop's web browser at:
##### https://super-ipmi4.cyber.local/
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/super-ipmi-login.JPG) 
##### Login using the provided username and password.
---
### `Mounting Virtual Media - Updating to ESXi 6.7x`
---
##### **Login through the Viewportal Web Client to access the shared folder referenced in this step.** 
##### https://viewportal.champlain.edu/portal/webclient/index.html#/launchitems 
##### Once you successfully RDP into a cyber.local box, navigate to the ipmi browser interface and log in like done in the previous step. In the horizontal options menu, select "Virtual Media".
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/virtual%20media.JPG)
##### Select the option 'CD-ROM Image'. In the section with 4 entry boxes, fill in the necessary host, path, user, and password to enable the mounting of the newer version of ESXi. 
##### _Ensure the .iso extension is on the end of the image you are mounting!_
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/480-SHAREE.JPG)
##### If all the information you entered is correct, when you press 'Mount', it will ask for a confirmation. If successful, there should be a mounted iso file on Device 1, and 'Mount' will be grayed out as shown below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/mount.JPG)

---
### `Install ESXi 6.7x`
---
##### To initiate the installation of EXSi 6.7x, navigate to 'Remote Control' in the horizontal options menu, then select 'iKVM/HTML5'.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/remote.JPG)
##### Selecting 'iKVM/HTML5' will open a new window in which you can remotely control the EXSi server and access its CLI.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/virt.JPG)
##### Reboot the server by selecting 'Power Control' then 'Set Power Reset' in the horizontal menu bar at the top of the window. Additionally, open up the virtual keyboard using the same horizontal menu bar, and be prepared to press F11 to launch the boot menu when prompted during the restart.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/reset.JPG)
##### Once successfully reaching the boot menu, you should be able to see a boot device `UEFI: ATEN Virtual CDROM YSOJ`. Highlight it and press Enter.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/bootmenu.JPG)
##### The ESXi installer should launch and will take a few minutes to do what it needs to do. 
##### When the server boots up, you will be greeted with `Welcome to the VMware ESXi 6.7.0 Installation` Press `(Enter) Continue` then accept the EULA by pressing `F11` in the virtual keyboard. 
##### A prompt will appear instructing the selection of a Disk to Install or Upgrade. Select the `Micron_1300_MTFD` SSD.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/diskinstall.JPG)
##### A prompt will appear due to the discovery of a previous ESXi installation and a VMFS datastore. 
##### Select the bottom option, `Install ESXi, overwrite VMFS datastore`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/exsivms.JPG)
##### Choose the keyboard layout (Default).
##### Set a root password. *Don't forget this or you will need to restart!*
##### You will be prompted to `Confirm Install`. Press `(F11)` on the virtual keyboard to proceed with the install.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/confirm.JPG)
##### Once the installation is complete, you will be prompted to remove installation data and reboot. Do this.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/reboi.JPG)
##### When the server has completed it's reboot and has finalized the install, press `F2` using the virtual keyboard to begin configuration.
---
### `More ESXi Configuration / Configuring the Management Network`
---
##### After pressing `F2` as mentioned in the previous step, the ESXi Server Configuration will open similar to that shown below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/esxiiii.JPG)
##### Using the Virtual Keyboard, navigate through the menu to configure the IPv4 address and hostname.
##### IPv4 Address: `Configure Management Network > IPv4 Configuration > Set static IPv4 address and network configuration`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/ipv4.JPG)
##### Hostname: `Configure Management Network > DNS Configuration > Use the following DNS server addresses and hostname`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/dns.JPG)
##### After these configurations are made, press `ESC` followed by a `Yes (Y)`, followed by another `ESC`. The settings should have been applied.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/manage.JPG)

---
### `Access the Web Interface`
---
##### From Viewportal, open up a web browser and type in the newly assigned hostname trailed by cyber.local (`https://super4.cyber.local/`)
##### Sign in using the credentials that were set up earlier during the updated installation of ESXi.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/webinterface.JPG)

---
### `Configure Datastores`
---
##### Inside the Web Interface, select the tab that says 'Storage' in the left-hand side column. In the pane on the right, select 'New datastore'.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/dataa.JPG)
##### 1. Select creation type > Create new VMFS datastore,
##### 2. Select device > Local ATA Disk Samsung SSD, Set the Name: datastore2-super4
##### 3. Select partitioning options > Use full disk, VMFS 6
##### 4. Ready to complete > Finish
##### The output to this process should look similar to the screenshot below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/wooop.JPG)
##### Navigate to the Storage pane using the Navigator column, select `datastore2-super4`, press `Datastore browser`, and `Create directory` called `isos`.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/datastr.JPG)
##### Select the newly created isos directory and upload both the VyOS 1.3 .iso and the xUbuntu-20.04 .iso from the `\\480-SHARE\isos\` folder.
##### Once complete, the Datastore browser should look something like this.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/2ch.JPG)

---
### `Creating a virtual 480-WAN and 480-LAN`
---
##### From here, it is now necessary to create new vSwitches for the 480-WAN and 480-LAN networks.
##### Using the Navigator column, select `Networking`. 
##### Within the Networking pane, select `Virtual switches` and `Add standard virtual switch`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/vswit.JPG)
##### Name the vSwitch `480-WAN`, press the `x` on Uplink 1, and click `Add`.
##### Create another new vSwitch named `480-LAN`, also press the `x` on Uplink 1, and click `Add`.
##### *once the vSwitches are created, port groups need to be created and assigned to their respective vSwitches*.
##### Navigate to the `Port groups` tab (directly to the left of Virtual switches), and click `Add port group`.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/porrtgroup.JPG)
##### Create two Port groups named 480-WAN and 480-LAN, and assign them to their respective vSwitches.
##### Once finished, the port groups panel showed both newly created vSwitches associated with the newly created port groups.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/portgroupassociate.JPG)

---
### `Deploying VyOS 1.3 Firewall Virtual Machine`
---
##### Select `Virtual Machines` in the Navigator column, and choose to `Create / Register VM`. The following options were specified during configuration.
##### 1) Select creation type: `Create a new virtual machine`
##### 2) Select a name and guest OS: `480-fw4` , `ESXi 6.5 virtual machine` , `Linux` , `Debian GNU/Linux 10 (64 bit)` *screenshot shows 9, it is 10*
##### 3) Select storage: `datastore2-super4`
##### 4a) Customize settings: Add 2 new network adapters *the button is near the top of the customization window - there should be 3 in total*
##### 4b) Customize settings: Assign network adapter 1 to `VM Network`, assign network adapter 2 to `480-LAN`, assign network adapter 3 to `480-WAN`
##### 4c) Reduce the Memory from 2048 MB to 1024 MB, and reduce the hard disk from 16 GB to 8 GB. Within the expanded `Hard disk 1` options, set Disk Provisioning to `Thin provisioned`.
##### 4d) Change the CD/DVD Drive 1 from Host device to `Datastore ISO file` and navigate to the VyOS .iso previously uploaded to the datastore.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/datastreee.JPG)
##### 5) Ready to complete - everything looks correct, press `Finish`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/finalset1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/thinprov2.JPG)
##### After completing the deployment, navigate back to `Virtual Machines` in the Navigator column and the new 480-fw4 is there. Right click it and select `Edit settings`. 
##### *Ensure the CD/DVD Drive 1 is connected!*
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/vyosvmsettings.JPG)
##### Launch the VM.
---
### `Configuring VyOS 1.3`
---
##### Default login information is vyos:vyos.
##### Once inside, type `install image` and press enter.
##### Enter all of the defaults throughout this installation process. Don't forget the password!
##### After completing the installation, reboot the box by typing `reboot`.
##### Log back in using the username `vyos` and the newly created password.
---
##### Begin configuration by elevating to configure mode, viewing the interfaces and deleting the MAC addresses that are already linked to them.
`vyos@vyos:~$ config` \
`vyos@vyos# show interfaces` \
`vyos@vyos# delete interfaces ethernet eth0 hw-id` \
`vyos@vyos# delete interfaces ethernet eth1 hw-id` \
`vyos@vyos# delete interfaces ethernet eth2 hw-id` \
`vyos@vyos# set interfaces ethernet eth0 address dhcp` \
`vyos@vyos# commit` \
`vyos@vyos# save` \
`vyos@vyos# show interfaces` \
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/showint.JPG)
##### Once there are no associated MAC addresses, right click the VM in VMware and shut it down (ungracefully).
##### Take a snapshot of the VM in its current shut down address-less state. This will be used for cloning later on.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/shut.JPG)
##### Additionally, go to the VM settings and remove network adapter 3 (480-LAN)
##### Once the snapshot has been acquired and the adapter has been deleted, power on the VM again. DHCP assigned an IPv4 address to eth0. 
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/inter.JPG)
##### Properly configure eth0 (Foster) with the static address of 192.168.3.44
`vyos@vyos:~$ config` \
`vyos@vyos# show interfaces` \
`vyos@vyos# delete interfaces ethernet eth0 address dhcp` \
`vyos@vyos# set interfaces ethernet eth0 address 192.168.3.44/24` \
`vyos@vyos# commit` \
`vyos@vyos# save`
##### Properly configure eth1 (480-WAN) with the static address of 10.0.17.2
`vyos@vyos# set interfaces ethernet eth1 address 10.0.17.2/24` \
`vyos@vyos# commit` \
`vyos@vyos# save`
##### Set the system DNS addresses and forwarding/listening information
`vyos@vyos# set system name-server 192.168.4.4` \
`vyos@vyos# set system name-server 192.168.4.5` \
`vyos@vyos# set service dns forwarding listen-address 10.0.17.2` \
`vyos@vyos# set service dns forwarding allow-from 10.0.17.0/24` \
`vyos@vyos# set service dns forwarding name-server 192.168.4.4` \
`vyos@vyos# set service dns forwarding name-server 192.168.4.5` \
`vyos@vyos# commit` \
`vyos@vyos# save`
##### Set the Gateway address
`vyos@vyos# set protocols static route 0.0.0.0/0 next-hop 192.168.3.250` \
`vyos@vyos# commit` \
`vyos@vyos# save`
##### Set NAT source rule to masquerade IP addresses coming from 10.0.17.0/24
`vyos@vyos# set nat source rule 10 description "NAT from eth1 to eth0 (480-WAN to Foster)"` \
`vyos@vyos# set nat source rule 10 outbound-interface eth0` \
`vyos@vyos# set nat source rule 10 source address 10.0.17.0/24` \
`vyos@vyos# set nat source rule 10 translation address masquerade` \
`vyos@vyos# commit` \
`vyos@vyos# save` 

---
### `Deploying xUbuntu WAN-based Virtual Machine`
---
##### Start this off the same way the VyOS virtual machine was launched, navigate to `Virtual Machines` and `Create / Register VM`.
##### The new VM is to be named `xubuntu-wan`, compatibility set `ESXi 6.7 virtual machine`, OS family `Linux` and OS version `Ubuntu Linux (64-bit)`.
##### For Select storage `datastore2-super4`.
##### When customizing settings, increase Memory from `1024 to 3072`, add a second default sized hard disk (ensure both the original and new ones are thin provisioning to save space), assign the `VM Network` to the Network Adapter 1 *this is only temporary so updates can be downloaded during VM install*, and lastly `point the CD/DVD drive 1 to the Datastore xubuntu ISO shown below`.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/ubunt.JPG)
##### Below is the overview of configuration just before the VM was deployed.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/ubuntuvm1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/ubuntuvm2.JPG)
##### Power on the newly deployed Ubuntu VM. The following steps run through the initial installation.
##### 1) `Install Xubuntu`
##### 2) `Continue` (Default Keyboard)
##### 3) `Continue` (Default - Download updates while installing Xubuntu)
##### 4) `Erase disk and install Xubuntu`
##### 5) `SCSI33(0,0,0)(sda) - 17.2 GB VMware Virtual disk`
##### 6) `Install now`
##### 7) Enter in Timezone, Username, Hostname, and Password. `Install`.
##### Once the installation is complete, you will be presented with this screen.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/complete.JPG)
##### Restart as instructed before logging in.
---
### `Generalizing then Configuring Xubuntu virtual machine`
---
##### The first step I took after logging in was to launch terminal and install git. This was so I could pull a script off of github which should help make this virtual machine easily cloneable. 
`sudo apt-get install git -y` \
`git clone https://github.com/gmcyber/480share`
##### Once the repository is cloned, find the `ubuntu-sealer.sh` bash script. This script does numerous tasks including wiping command history, clearing ssh keys, wiping the hostname, installing openssh-server, installing vm-tools-desktop, halts apt updates and upgrades, among other things.
##### Make sure you are in root, then traverse back to the git repository.
`chmod +x ubuntu-sealer.sh` *This will make the script executable with a ./* \
`./ubuntu-sealer.sh` \
`cd ..` \
`rm -rf 480share/` \
`shutdown -h now` 
##### Once it has completely shutdown, go into the ESXi VM settings and switch the CD/DVD drive 1 to point at `Host Device` instead of the Datastore ISO.
##### At this point, take a Base snapshot of the Xubuntu VM.
---
##### Once the snapshot has been taken, go back into the VM settings and change Network Adapter 1 from `VM Network` to `480-WAN`. Boot up the VM.
##### Log in and click the networking icon near the top right corner then select `Edit Connections...`
##### Assign static networking information to the box using an IP from 480-WAN. See below for my specific config.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/wiredconn.JPG)
##### Disconnect and reconnect the network connection to utilize the newly entered ipv4 information.
---
##### Test 1 - `tracepath champlain.edu -bm 4`
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/test1.JPG)
##### Test 2 - Navigate to `champlain.edu` over the 480-WAN with web browser.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/test2.JPG)
---
##### There you have it! It works!