---
# **`Milestone 7`**
---
### `Overview`
---
##### This milestone had the following goals in mind:
* Deploy three centos VMs and two ubuntu VMs using utility function.
* Grab all of their IP addresses and hostnames in INI format - very ansible friendly.
* Ansible ping against both ubuntu and centos servers.
* Ansible playbook pushing SSH keys and passwordless login/sudo for a specific user.
* Ansible playbook reconfiguring centos and ubuntu servers from DHCP IPv4 address to static IPv4 addresses.
---
### `Deploy VMs using Util Function`
---
[Utility Script](https://github.com/benjaminfretz98/SYS480/blob/master/480/scripts/utility.ps1)
##### Using the function "deployVM" in the utility script linked above, I typed the following commands to deploy the machines:
`deployVM -cloneType L -sourceVM “centos.7.base.f20” -VMname “centos-1”` \
`deployVM -cloneType L -sourceVM “centos.7.base.f20” -VMname “centos-2”` \
`deployVM -cloneType L -sourceVM “centos.7.base.f20” -VMname “centos-3”` \
`deployVM -cloneType L -sourceVM “xubuntu-blue” -VMname “ubuntu-1”` \
`deployVM -cloneType L -sourceVM “xubuntu-blue” -VMname “ubuntu-2”`
##### To grab and print the IPs in an ansible-friendly format, use the function "dynamicIp" in the utility script linked above:
`dynamicIp centos-*` \
`dynamicIp ubuntu-*`
##### Next step is to copy and paste these printed lists into the file named "ansible_provision_7.txt". This file is the ansible inventory file for hosts with DHCP addresses, hence why the newly created boxes need to have the new addresses pasted in.
---
### `Ansible Ansible Ansible`
---
##### All ansible inventory files, playbooks, and jinja templates can be found [here](https://github.com/benjaminfretz98/SYS480/tree/master/480/ansible).
##### Here are the links to the `inventory files` used throughout this milestone:
* [ansible_provision_7.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_7.txt)
* [ansible_provision_7_networking.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_7_networking.txt)
##### Here are the links to the `ansible-playbooks` used throughout this milestone:
* [push_public_key.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/push_public_key.yml)
* [centos-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/centos-networking.yml)
* [ubuntu-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ubuntu-networking.yml)
##### Here are the links to the `jinja templates` used throughout this milestone:
* [files/centos/ifcfg-script.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/centos/ifcfg-script.j2)
* [files/ubuntu/ifcfg-script.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/ubuntu/ifcfg-script.j2)
---
### `Ansible ping to hosts`
---
##### Run the following command using the [ansible_provision_7.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_7.txt) inventory file and the ansible module of ping.
`ansible linux_server -m ping -i ansible_provision_7.txt -u deployer --ask-pass`
##### This should send the ansible ping to both groups contained within [linux_server] in the inventory file (ubuntu_server and centos_server).

---
### `Generating SSH Key to push`
---
##### Pretty simple to generate this:
`ssh-keygen -t rsa`
##### To then ensure this key is being used when running ansible, add it to your ssh-agent with the following two commands:
`eval $(ssh-agent)` \
`ssh-add`
##### This should be good to go - if ansible works with this but eventually errors out for seemingly no reason, rerun these two commands above`
---
### `Using ansible to deploy SSH keys and passwordless login/sudo to both ubuntu and centos servers`
---
##### In [ansible_provision_7.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_7.txt), both groups of centos and ubuntu are listed as children of the linux group, making it possible to run this against both OS in one fell swoop.
`ansible-playbook -i ansible_provision_7.txt -u deployer -K --ask-pass push_public_key.yml`
##### Once that command is run (you must be within the correct directory to access all these files), the playbook should successfully run.
##### To test this, simply ssh into any of the above boxes with the deployer user. This should not prompt for a password, and once on the box, `sudo -i` shouldn't either.
---
### `Static networking`
---
##### The final part of this milestone was to change the host IP addresses from DHCP to static addresses utilizing the [ansible_provision_7_networking.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_provision_7_networking.txt) inventory file and the two jinja templates for [centos](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/centos/ifcfg-script.j2) and [ubuntu](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/ubuntu/ifcfg-script.j2). These jinja templates are being called within the respective OS playbooks [centos-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/centos-networking.yml) and [ubuntu-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ubuntu-networking.yml)
##### Before this will work successfully, you must ensure that the DHCP IP addresses are accurate within the inventory file and you need to have specified the corresponding new static IP addresses. Once the files have been updated properly, run the following commands:
`ansible-playbook -i ansible_provision_7_networking.txt centos-networking-yml` \
`ansible-playbook -i ansible_provision_7_networking.txt ubuntu-networking-yml`
##### If nothing errors out, give the boxes a few minutes to figure it out (take on the new addresses and reboot). I had to manually reboot two of the centos boxes a second time because it seems they had hung.
##### To confirm that this playbook executed successfully, run the `dynamicIp` utility function to grab the new addresses from the boxes and display them in the CLI.
`dynamicIp centos-*` \
`dynamicIp ubuntu-*`

---



