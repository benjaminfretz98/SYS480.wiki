---
# **`Milestone 4.4`**
---
### `Configuring CentOS7`
---
##### Configure the CentOS7 box with the following:
* Hostname `fog`
* Named Sudo User `useradd bfretz > passwd bfretz > usermod -aG wheel bfretz`
* Nmtui- IPv4 Configuration `10.0.17.5/24` Gateway `10.0.17.2` DNS `10.0.17.4` Search domains `fretz.local`      
  ![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/nmtui.JPG)
* `systemctl restart network`
* The configured centos options are all demonstrated in the following screenshot                               
  ![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/centos10.JPG)
---
### `Creating DNS record for FOG on DC`
---
##### On the xubuntu-wan, ssh into the dc using `ssh bfretz-adm@dc` then run the following PowerShell command to add the DNS record
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/adddnsd.JPG)

---
### `Configuring Disks`
---
##### To begin run the following commands:
`fdisk -l` this will display the disks and partitions on the system. 
##### We will be using the second disk `/dev/sdb` (the larger one) to store FOG images. Using the command `fdisk /dev/sdb` along with the following highlighted configuration options, configure the FOG disk.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/disks1.JPG)
##### Running the command `fdisk -l` again should reveal the newly created Disk partition called `/dev/sdb1`
##### Now we want to convert the new partition to ext4. Run the following highlighted command:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/disks2.JPG)
##### Once that is done, type `mkdir /images`
##### Following the creation of that directory, type `nano /etc/fstab` and CAREFULLY add in the highlighted line in the screenshot below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/disks3.JPG)
##### Finally - run the commands:
`mount -a` \
`mount`
##### Success will show at the very bottom the drive successfully mounted on /images 
`/dev/sdb1 on /images type ext4`

---
### `Installing Fog`
---
##### The first thing necessary is to install git using:
`yum install git -y`
##### Next create the directory `foginstall` underneath the named sudo user (bfretz) home directory, cd into the new directory, and clone the github repository for fog using the commands in the following screenshot:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/fog1.JPG)
##### After cloning, navigate to the directory `/foginstall/fogproject/bin` and run the bash installation script stored within using the following commands:
`sudo ./installfog.sh` \
`Y` Disable SELinux \
`N` Do NOT disable the firewall \
`[1]` RedHat \
`N` Normal Server installation \
`N` Do NOT change the network interface \
`N` Do NOT set up a router address for the DHCP server \
`N` Do NOT have DHCP handle DNS \
`N` Do NOT use the FOG server for DHCP services \
`N` Do NOT install additional language packs (internationalization support) \
`Y` Encrypt connections with HTTPS \
`N` Do NOT change the hostname \
`Y` Continue with installation
##### The installation will halt here, and the next steps are to enable certain services on fog's firewall as well as execute a permissions change on the /images directory. To begin, SSH into the Centos box from xubuntu-wan:
`ssh bfretz@fog`
##### execute the chown:
`chown -R root:fogproject /imgages`
##### add the following services to the firewall then reload it:
`firewall-cmd --permanent --add-service=ftp --add-service=dhcpv6-client --add-service=mountd --add-service=mysql --add-service=nfs --add-service=proxy-dhcp --add-service=rpc-bind --add-service=ssh --add-service=tftp --add-service=https` \
`firewall-cmd --reload`
##### Once this is done, navigate to `https://fog/fog/management` in a browser on ubuntu-wan and hit install. Once this completes, return back to the CentOS terminal and hit `[Enter]`
##### This will take a bit to finish installing FOG, but once it is done, return back to the web browser and login in order to change the default credentials.
##### Once logged in successfully, you will be greeted with green storage nodes showing they are empty but ready for usage. Navigate to the 'Users' tab in the top menu bar, then select `List All Users` and select `Fog`. From here, click the `Change password` tab and set the password to a strong non-default password.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/changepass.JPG)

---
### `Milestone 4.4 Deliverable Image - Successful FOG install`
---
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/successfulfog.JPG)

---

