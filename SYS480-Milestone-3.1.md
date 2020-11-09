---
# **`Milestone 3.1`**
---
### `Mounting Windows Server 2019 ISO`
---
##### To mount the ISO, follow the same process explained in Milestone 1 underneath [the 'Configure Datastores' section](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-1#configure-datastores), but this time select the iso named `SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_-2_X22-29752`.
##### *Note - do not actually create any new datastores, only refer to the part covering the uploading of isos.*
---
### `Deploying Windows VM`
---
##### Click 'Virtual Machines' in the Navigator column, then 'Create / Register VM'. This will be deployed with similar settings to those in milestone 1 when the VyOS and Ubuntu boxes were deployed. 
##### I used the same name as in the documentation, `server-2019-gui`, 
##### I used computability of `ESXi 6.5`, decided by choosing the previous version than what I currently have installed (ESXi 6.7), 
##### the Guest OS family is `Windows`, and 
##### the Guest OS version is `Microsoft Windows Server 2016 or later (64-bit)`. 
##### Same as the others, Windows Server 2019 is being stored on the larger datastore (datastore2).
##### Recommended settings under **4 Customize Settings** are good for the most part. Add a second hard drive, and make sure both of them are thinly provisioned. Set the network adapter to `VM Network` to make updating possible initially, but this will be later changed. Point the CD/DVD Drive 1 to the recently mounted Windows Server 2019 ISO.
##### *Note - this process is very similar (aside from the settings specified above) to the one covered in more detail with pictures [here](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-1#deploying-vyos-13-firewall-virtual-machine)*. 
##### Finish and turn on the Virtual Machine. 
---
### `Installing a cloneable/clean version of Windows Server 2019`
---
##### Begin going through the Window installation, using a custom new installation and installing it on one of the two virtual hard disks associated with the box. 
##### The first important thing to note is when requested to pick an administrator password, **Do not enter one in*
##### To skip this step, alt-tab out of the VM and open the On-Screen Keyboard using the Windows search bar. 
##### Within the virtual keyboard, press `CTRL` + `SHIFT` + `F3` ![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/on-screen-keyboard.JPG)
##### Once the box automatically reboots, press 'Yes' if network discovery prompt appears. Do **NOT** press OK in the System Preparation Tool, just move it to the side.
##### Launch a command prompt and type `sconfig`
##### Change the time zone to Eastern Time (US and Canada), change `Windows Update Settings:` to (M)anual, Download and Install ALL Updates, and SKIP the Windows Activation. The box will likely reboot numerous times. Continue ignoring the System Preparations Tool and continue re-launching cmd and downloading/installing all updates until there are no more to install. 
##### Additionally, install VMWare Tools. This is done by right-clicking the VM, hovering over `Guest OS` and selecting `Install VMware Tools`
---
### `Deploy local admin user`
---
##### To deploy a local admin user, launch PowerShell as an administrator and run the following commands.
##### `New-LocalUser -Name <username>`
##### `Add-LocalGroupMember -Group 'Administrators' -Member 'bfretz-adm'`
##### Also create a deployer admin user with a password that DOES NOT EXPIRE
##### `New-LocalUser -Name deployer -Description deployer -FullName deployer -PasswordNeverExpires`
##### `Add-LocalGroupMember -Group Administrators -Member deployer`

---
### `Installing OpenSSH Server / Defaulting SSH into PowerShell`
---
##### To start, add a new windows capability for an Open SSH server.
`Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0`
##### Start the service, set startup to automatic, and configure windows to ask for credentials within console shell over a GUI
`Start-Service sshd` \
`Set-Service -name sshd -StartupType Automatic` \
`Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true`
##### Set SSH Default to PowerShell instead of CMD shell
`New-ItemProperty -Path HKLM:\Software\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force`

---
### `Launch Disk Cleanup Tool`
---
##### Click on the Windows search bar and type 'Disk Cleanup'. Launch the tool and select all the files and click 'OK'.
---
### `Finalize the generalized version of Windows Server 2019`
---
##### Turn attention to the `System Preparation Tool 3.14` that was moved to the side when initially launching Windows Server 2019. Running this tool is the last step to readying the server for its generalized snapshot. 
##### Select the following options: Enter System Out-of-Box Experience (OOBE), Generalize, Shutdown
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/generalize.JPG)
##### After the intimidating error box pops up, reboot the box. The System Prep Tool will pop up again. Repeat this step, and this time the box should successfully generalize and shut down.
##### To skip the annoying part at the beginning of launching a new box from one of the base vms, push the "unattend.xml" file when generalizing
`wget https://raw.githubusercontent.com/gmcyber/480share/master/unattend.xml -outfile unattend.xml` \
`C:\Windows\System32\Sysprep` \
`./sysprep.exe /generalize /oobe /shutdown /unattend:unattend.xml`

---
### `Domain Controller Networking / Hostname`
---
##### While the VM is still shut down, traverse to its settings menu and change the Network Adapter from `VM Network` to `480-WAN`.
##### Boot up the box, select default language and create an admin password. Login to the box, launch command prompt and type `sconfig`
##### Press option `8) Network Settings` then select the only network adapter `1`. 
##### Assign the following networking information
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/nic.JPG)
##### Once the IP address is set, you will be prompted for Network Discovery and select `Yes` to avoid a headache later on.
##### Return to the previous menu using option `4)`. Select option `2` to change the computer name. I changed mine to `dc`.
---
### `Remotely Connecting to the Domain Controller`
---
##### From here moving forward, almost (if not all) configurations will be made using SSH from the xubuntu server into the DC
##### Due to previous steps, Open SSH is set up and running so to start we launch the ubuntu box, open a terminal and attempt to connect with the DC:
`ssh bfretz-adm@10.0.17.4`
##### Confirm the connection with `(y)` then type in the password when prompted.
##### The terminal should change to a PowerShell shell meaning the connection was successful.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/succes.JPG)

---
### `Configuring ADDS and DNS using PowerShell`
---
##### Ensure configurations are being completed in the PowerShell SSH session with the DC from Ubuntu
##### Start with ADDS - Type the following:
`Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools` \
`Install-ADDSForest -DomainName fretz.local`
##### This should automatically disconnect you once it restarts to finalize the new forest. Give it time to boot up, then reconnect using SSH.
---
##### Once back on the box, add some domain permissions for bfretz-adm:
`Add-AdGroupMember -Identity "Domain Admins" -Members bfretz-adm`

---
##### DNS comes next. When the forest is created, a primary forward lookup zone is made automatically. We need to create a primary reverse lookup zone, then add A records for each host we currently have on the network. 
`Add-DnsServerPrimaryZone -NetworkID "<networkid/cidr>" -ReplicationScope "Forest"` \
`Add-DnsServerResourceRecordA -Name <hostname> -ZoneName "<domain.local> -AllowUpdateAny -IPv4Address "<IPv4 Address> -TimeToLive 01:00:00 -CreatePTR`
##### The actual commands I ran for this specific setup are shown in the screenshot below.
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/largedns.JPG)
##### *Note - an error appeared because the forward resource record for dc already exists, I ran the command to create the associated reverse PTR record*
##### *Also note - change the DNS address on the ubuntu box from `10.0.17.2` to `10.0.17.4` and add `fretz.local` under 'Search Domain'*
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/newwwwdns.JPG)

---
### `Configuring DHCP using PowerShell`
---
##### The following commands: install dhcp, create address pool, set default gateway, specify dns name of dhcp server, set dns domain name, set dns server address, authorize the dhcp server in AD. *in order*
`Install-WindowsFeature -Name 'DHCP' -IncludeManagementTools` \
`Add-DhcpServerV4Scope -Name "Workstations" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active` \
`Set-DhcpServerV4OptionValue -OptionID 3 -Value 10.0.17.2 -ScopeID 10.0.17.0 -ComputerName dc.fretz.local` \
`Set-DhcpServerV4Optionvalue -DnsDomain fretz.local -DnsServer 10.0.17.4`
`Add-DhcpServerInDC`
##### Notify Server Manager that the DHCP server has been configured, then restart the server.
`Set-ItemProperty -Path registry::HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\ServerManager\Roles\12 -Name ConfigurationState -Value 2` \
`Restart-Service dhcpserver`

---
### `Installing Remmina on Ubuntu (for RDP to Domain Controller)`
---
##### Install the remmina package
`sudo apt install remmina -y`

---
### `Enable RDP on Domain Controller`
---
##### SSH into the DC from Ubuntu and enable RDP using the following two commands:
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/rulefirewall1.JPG)
##### Once these two are run successfully, RDP should be possible from the ubuntu box.
---
##### This is the end of Milestone 3.1
---


