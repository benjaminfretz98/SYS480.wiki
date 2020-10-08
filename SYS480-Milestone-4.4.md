---
# **`Milestone 4.4`**
---
### `Configuring CentOS7`
---
##### Configure the CentOS7 box with the following:
* Hostname `fog`
* Named Sudo User `useradd bfretz > passwd bfretz > usermod -aG wheel bfretz`
* Nmtui- IPv4 Configuration `10.0.17.5/24` Gateway `10.0.17.2` DNS `10.0.17.4` Search domains `fretz.local`      
  ![](https://github.com/benjaminfretz98/SYS480/blob/master/nmtui.JPG)
* `systemctl restart network`
* The configured centos options are all demonstrated in the following screenshot                               
  ![](https://github.com/benjaminfretz98/SYS480/blob/master/centos10.JPG)
---
### `Creating DNS record for FOG on DC`
---
##### On the xubuntu-wan, ssh into the dc using `ssh bfretz-adm@dc` then run the following PowerShell command to add the DNS record
![](https://github.com/benjaminfretz98/SYS480/blob/master/adddnsd.JPG)

---
### `Configuring Disks`
---
##### To begin run the following commands:
`fdisk -l` this will display the disks and partitions on the system. 
##### We will be using the second disk `/dev/sdb` (the larger one) to store FOG images. Using the command `fdisk /dev/sdb` along with the following highlighted configuration options, configure the FOG disk.
![](https://github.com/benjaminfretz98/SYS480/blob/master/disks1.JPG)
##### Running the command `fdisk -l` again should reveal the newly created Disk partition called `/dev/sdb1`
##### Now we want to convert the new partition to ext4. Run the following highlighted command:
![](https://github.com/benjaminfretz98/SYS480/blob/master/disks2.JPG)
##### Once that is done, type `mkdir /images`
##### Following the creation of that directory, type `nano /etc/fstab` and CAREFULLY add in the highlighted line in the screenshot below:
![](https://github.com/benjaminfretz98/SYS480/blob/master/disks3.JPG)
##### Finally - run the commands:
`mount -a` \
`mount`
##### Success will show at the very bottom the drive successfully mounted on /images 
`/dev/sdb1 on /images type ext4`
---