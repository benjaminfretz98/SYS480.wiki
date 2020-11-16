---
# **`Milestone 9`**
---
### `Overview`
---
##### This milestone we create AD security groups, created a named domain administrator account, and parse a CSV to create 100 AD users located within the new security groups and assign them randomly generated passwords.
---
### `Relevant files`
---
Ansible inventory file: [ansible_production_9.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_production_9.txt) \
Ansible playbook: [windows-security-groups-and-users.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/windows-security-groups-and-users.yml) \
Jinja Template: [security-groups.ps1.j2](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/windows/security-groups.ps1.j2) \
User CSV file: [test-users.csv](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/test-users.csv) \
User CSV file with PASSWORDS: [test-users-with-PASSWORDS.csv](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/test-users-with-PASSWORDS.csv) \
Random password gen bash script: [pw.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/pw.sh) 

---
### `Random password generation`
---
To generate the random passwords for the users contained in [test-users.csv](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/test-users.csv), run the bash script [pw.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/pw.sh) against [test-users.csv](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/test-users.csv) and pipe the output to the new file, [test-users-with-PASSWORDS.csv](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/test-users-with-PASSWORDS.csv). \
To do the above, use the command `./pw.sh files/test-users.csv > files/test-users-with-PASSWORDS.csv`

---
### `Ansible playbook`
---
*It is important to note that there are multiple variables defined within [server:vars] in ansible_production_9.txt which are called in the playbook*
##### To run the playbook (which calls the jinja template) against the inventory file, run the command below
`ansible-playbook -i ansible_production_9.txt -u Administrator@blue4.local --ask-pass windows-security-groups-and-users.yml`
##### Note, for this to work properly the ansible user contacting the domain controller must be a domain ADMIN. Deployer is a Domain User, so the Administrator account needed to be called here.

---