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


