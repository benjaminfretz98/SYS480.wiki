---
# **`Milestone 4.1`**
---
### `Uploading CentOS-7 .iso`
---
##### As done with the other .iso files, retrieve the CentOS-7-x86_64-DVD-2003 from foster-synology and upload it to datastore2
![](https://github.com/benjaminfretz98/SYS480/blob/master/cenyosdvd.JPG)

---
### `Creating CentOS Virtual Machine on ESXi`
---
##### Within the ESXi server, select the option to Create a new VM
##### Use the following screenshots to guide the options you want to select. Things to pay close attention to are highlighted.
![](https://github.com/benjaminfretz98/SYS480/blob/master/centos1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/centos2.JPG)
##### Initially we will configure the NIC with the `VM Network` but will later configure it to the `480-WAN`
##### Ensure that both the original, and the new hard disk are thinly provisioned!
![](https://github.com/benjaminfretz98/SYS480/blob/master/centos3.JPG)