---
# **`Milestone 11`**
---
### `Overview`
---
This milestone consisted of the wiping of our ESXi environments. We did this by completely wiping the ESXi image and then installing Ubuntu Server 20.10 onto the Super-IPMI. To do this we followed a similar process to what I covered in [Milestone 1](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-1#mounting-virtual-media---updating-to-esxi-67x) except we used the ubuntu server iso file. Once Ubuntu Server 20.10 was up and running on the Super-IPMI, the rest of the milestone was as follows:
* Create a deployer sudo user and named user in groups adm, sudo, and docker
* Set up passwordless SSH between my xubuntu deployer box and this ubuntu server
* Statically assign IP address for Ubuntu Server 20.10
* Install docker and docker-compose
* Install sshfs to xubuntu deployer box then mount a folder to the Ubuntu Server 20.10
---
### `Set up Passwordless SSH`
---
I did this with Ansible. I already have the playbook [push_public_key.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/push_public_key.yml) for pushing ssh keys to an linux computers, so I used it again. I changed my inventory file to point towards the DHCP address of my Ubuntu Server 20.10 (the server I want to push keys to). I have already covered this topic (generating keys and ansible push) in further detail [here](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-7#generating-ssh-key-to-push). 

**Note to self:** In the playbook [push_public_keys.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/push_public_key.yml), I had to add `become: true` underneath the tasks that created the `~/.ssh/` directory and the `~/.ssh/authorized_keys file`. This was because I was trying to create the `/home/bfretz/.ssh/` directory with my deployer user and it did not have the proper permissions. Once this was done the playbook ran successfully... BUT... for some reason the server was still requesting a password from me when I tried connecting as bfretz. After some extensive troubleshooting I realized this was because the `/home/bfretz/.ssh/` directory had been created by root, meaning the permissions to access it needed to be root. Using chown, I changed the permissions of the .ssh directory from `root:root` to `bfretz:bfretz`, then passwordless SSH worked for my named user.

---
### `Static networking`
---
I also did this with ansible. The playbook [ubuntu-networking.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ubuntu-networking.yml) made this quite easy. I just had to make sure all the variables being called in the playbook and jinja template were located inside my inventory file. Once done, this also ran without a hitch. I have covered the specific command syntax and linked all relevant files [here](https://github.com/benjaminfretz98/SYS480/wiki/SYS480-Milestone-7#static-networking).

---
### `Docker`
---
The process for installing docker is covered in depth here: https://docs.docker.com/engine/install/ubuntu \
Below I have listed the commands which I used to install docker and docker-compose. To start, add and install the repository:
* `sudo apt-get update`
* `sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo apt-key fingerprint 0EBFCD88`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`

Next we download docker itself:
* `sudo apt-get update`
* `sudo apt-get install docker-ce docker-ce-cli containerd.io`

Test that docker installed successfully by running:
* `sudo docker run hello-world`

Finally, we run some commands to download docker-compose, give it executable permissions, then test and see if it works by checking the version:
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `chmod +x /usr/local/bin/docker-compose`
* `docker-compose -v`

---
### `SSHFS`
---
