---
# **`Milestone 4.1`**
---
### `Uploading CentOS-7 .iso`
---
##### As done with the other .iso files, retrieve the CentOS-7-x86_64-DVD-2003 from foster-synology and upload it to datastore2
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/cenyosdvd.JPG)

---
### `Creating CentOS Virtual Machine on ESXi`
---
##### Within the ESXi server, select the option to Create a new VM
##### Use the following screenshots to guide the options you want to select. Things to pay close attention to are highlighted.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos2.JPG)
##### Initially we will configure the NIC with the `VM Network` but will later configure it to the `480-WAN`.
##### Ensure that both the original, and the new hard disk are thinly provisioned!
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos3.JPG)
##### With those settings, go ahead and create this VM. Once it is created, navigate to vSphere using Ubuntu WAN and begin the CentOS installation process.
---
### `Installing CentOS-7`
---
##### Begin by launching the web console of the new box from vSphere. Once it is up, begin the installation process. Defaults work initially (language / keyboard)
##### For the initial installation options, reference the following screenshots.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/Centos4.JPG)
##### Ensure you install it on smaller of the two hard disks - the larger hard disk will be for storing FOG images later on.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos5.JPG)
##### Under the `Software Selection` option, ensure you have selected Infrastructure Server.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos6.JPG)
##### Turn on networking if you want things to update during the installation process.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos7.JPG)
##### In addition to setting a root password, create a `deployer` account with administrative privilege.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos8.JPG)
##### After updates have concluded, select the Reboot button to finalize the installation.
##### Once the box is up and running, log in using the root account and type:
`yum -y update`
##### Once that process is complete, complete the process of system generalization for this Centos image. 
##### Use the following commands:
`yum clean all` \
`sys-unconfig`
##### Once the CentOS VM is completely shutdown (confirm in vSphere Client) do the following things in order:
* Edit settings > CD/DVD drive1 > Set it to `Client Device`
* Take a snapshot of the VM while it is still shut down and name it "Base"
##### After the snapshot has completed, open up the VM settings once more and switch the Network Adapter 1 from `VM Network` to `480-WAN`. The box will be given an IP address automatically from the previously configured DHCP server on the DC.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos9.JPG)

---
