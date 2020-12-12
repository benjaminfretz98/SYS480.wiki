---
# **`Milestone 8`**
---
### `Prerequisites`
---
##### 1.) Create three base VMs (Windows Server 2019 - Core and GUI, and Windows 10 LTSC)
##### 2.) Follow Sysprep steps laid out [here](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-3.1#deploy-local-admin-user) to create these boxes
---
### `Overview`
---
##### `This milestone had the following goals in mind:`
##### Milestone goals:
##### 1) Deploy clone of Windows Server Core VM and using different ansible playbooks network it then configure it as a domain controller using ansible
##### 2) Using Ansible, create a hierarchy of custom AD organizational units on the new domain controller 
##### 3) Deploy clone of Windows Server GUI and using different ansible playbooks network it then join it to the domain as a GUI management server
##### 4) Deploy two clones of Windows 10 LTSC as workstations and using different ansible playbooks network them, join them to the domain, install software with chocolatey, change power settings to high performance, and enable RDP
---
### `Ansible Ansible Ansible`
---
##### `Listed below are all the ansible inventory files, playbooks, and jinja templates used throughout this milestone:`
##### `Ansible Inventory Files`
* [ansible_provision_8.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_8.txt) is the original inventory file I used before creating the hierarchy
* [ansible_production_8.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_production_8.txt) is the inventory file I used throughout most of the milestone, making small changes as I went
##### `Ansible Playbooks`
* [vyos-static-mapping.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/vyos-static-mapping.yml)
* [windows-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-networking.yml)
* [windows-domain.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-domain.yml)
* [windows-organizational-units.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-organizational-units.yml)
* [domain-joiner.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/domain-joiner.yml)
* [windows-software.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-software.yml)
* [power.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/power.yml)
* [rdp.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/rdp.yml)
##### `Jinja Templates`
* [dhcp-to-static.ps1.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/windows/dhcp-to-static.ps1.j2)
* [organizational-units.ps1.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/windows/organizational-units.ps1.j2)
---
### `Milestone 8.1`
---
##### The first thing I did was deploy the clone of dc-blue4 using my utility function [deployVM](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1)
##### I made sure this did not turn on at deployment. I then used another utility function I created called `getMac` to grab dc-blue4's MAC address, then statically mapped an IP address for the box in the VYOS firewall using ansible:
`getMac dc-blue4` \
`ansible-playbook -i ansible_provision_8.txt -u vyos --ask-pass vyos-static-mapping.yml`
##### Once the static map was created, then I powered on dc-blue4 and let it grab the dhcp address. SSH should be possible if sysprep was done correctly, so next we want to change the IP from DHCP provisioned to a static address. Ensure dc-blue4 and it's IP are in the ansible inventory, and the correct group and variables are being called in the playbook / jinja template.
`ansible-playbook -i ansible_production_8.txt --ask-pass windows-networking.yml`
##### Once playbook has completed, test with an SSH back into the box confirming that DHCP is now disabled.
##### If playbook has successfully executed, now it is time to create the new forest with another ansible playbook
`ansible-playbook -i ansible_production_8.txt --ask-pass windows-domain.yml`
##### Once this is completed and the box has rebooted, SSH in now using `deployer@blue4@10.0.5.5`. If it all went well, a whoami and hostname should show that I am now part of blue4.local domain.
---
### `Milestone 8.2`
---
##### In this part of the milestone we use ansible to create numerous AD organizational units using the following:
* [ansible_production_8.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_production_8.txt)
* [windows-organizational-units.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-organizational-units.yml)
* [organizational-units.ps1.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/windows/organizational-units.ps1.j2)

`ansible-playbook -i ansible_production_8.txt --ask-pass windows-organizational-units.yml`
##### The playbook references the jinja template `organizational-units.ps1.j2`
---
### `Milestone 8.3`
---
##### This part of the milestone is very similar to Milestone 8.1 except for a few key differences:
* Rather than deploying Windows Server 2019 Core, we are deploying a cloned Windows Server 2019 GUI and naming it `neilyoung-blue4`
* Rather than using windows-domain.yml to create a new domain, we use domain-joiner.yml to join to the existing blue4.local
* Within domain-joiner.yml, make sure to specify the domain OU you want this box to be contained within

##### The first thing I did was deploy the clone of neilyoung-blue4 using my utility function [deployVM](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1)
##### I made sure this did not turn on at deployment. I then used another utility function I created called `getMac` to grab neilyoung-blue4's MAC address, then statically mapped an IP address for the box in the VYOS firewall using ansible:
`getMac neilyoung-blue4` \
`ansible-playbook -i ansible_provision_8.txt -u vyos --ask-pass vyos-static-mapping.yml`
##### Once the static map was created, then I powered on neilyoung-blue4 and let it grab the dhcp address. SSH should be possible if sysprep was done correctly, so next we want to change the IP from DHCP provisioned to a static address. Ensure neilyoung-blue4 and it's IP are in the ansible inventory, and the correct group and variables are being called in the playbook / jinja template.
`ansible-playbook -i ansible_production_8.txt --ask-pass windows-networking.yml`
##### Once playbook has completed, test with an SSH back into the box confirming that DHCP is now disabled.
##### If playbook has successfully executed, now it is time to join the existing domain with another ansible playbook
`ansible-playbook -i ansible_production_8.txt --ask-pass domain-joiner.yml`
##### Once this is completed and the box has rebooted, SSH in now using `deployer@blue4@10.0.5.6`. If it all went well, a whoami and hostname should show that I am now part of blue4.local domain.
---
### `Milestone 8.4`
---
##### This part of the milestone we will deploy two workstations from the Windows 10 LTSC Base VM, again using the [deployVM](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1) function.
##### Once the two of them are deployed, use the utility function [dynamicIp](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1) to grab the two DHCP addresses of these boxes
`dynamicIp workstation-*`
##### Add these DHCP address into the inventory file under the appropriate group and ensure necessary vars are contained within the file as well (dns server, ansible_user, etc)
##### Once the inventory file is populated with these addresses and hostnames, ensure the domain-joiner playbook is now pointing towards the inventory file group which these workstations are contained in (windows_workstation) then run the playbook to join both boxes to blue4.local
`ansible-playbook -i ansible_production_8.txt --ask-pass domain-joiner.yml`
##### Once successful, SSH into one of the boxes using domain credentials to ensure proper domain join.
`ssh deployer@blue4@10.0.5.78`
##### Next step is to use ansible to install numerous pieces of software onto these workstations with chocolatey
`ansible-playbook -i ansible_production_8.txt --ask-pass windows-software.yml`
##### To confirm this worked, on the workstation type in:
`choco list --localonly`
##### If it can't find the command, reboot the box and try again :)
---
### `Milestone 8.5`
---
##### In this milestone we change the windows power mode to "High performance" then enable rdp with two separate playbooks.
`ansible-playbook -i ansible_production_8.txt --ask-pass power.yml`
##### To test this success type `powercfg -list`
##### Then run playbook to enable rdp
`ansible-playbook -i ansible_production_8.txt --ask-pass rdp.yml`
##### To test this, go to xubuntu-wan, open Remmina and try to login as a domain ADMINISTRATOR and it will work!
