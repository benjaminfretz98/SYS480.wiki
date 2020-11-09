---
# **`Milestone 8`**
---
### `Overview`
---
##### `This milestone had the following goals in mind:`
##### 1) Deploy clone of Windows Server Core VM and using different ansible playbooks network it then configure it as a domain controller using ansible
##### 2) Using Ansible, create a hierarchy of custom AD organizational units on the new domain controller 
##### 3) Deploy clone of Windows Server GUI and using different ansible playbooks network it then join it to the domain as a GUI management server
##### 4) Deploy two clones of Windows 10 LTSC as workstations and using different ansible playbooks network them, join them to the domain, install software with chocolatey, change power settings to high performance, and enable RDP
---
### `Ansible Ansible Ansible`
---
##### `Listed below are all the ansible inventory files, playbooks, and jinja templates that were used throughout the milestone:`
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

##### 1.) Create three base VMs (Windows Server 2019 - Core and GUI, and Windows 10 LTSC)
##### 2.) Follow Sysprep steps laid out [here](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-3.1#deploy-local-admin-user) to create these boxes