---
# **`Milestone 13`**
---
### `Overview`
---
This milestone we learned the basics of Docker Swarm. We used AWS as the environment to deploy our swarm in. First we created a new security group in AWS called 480Swarm, and enabled numerous ports necessary for the swarm to function properly. I then launched 3 AWS EC2 instances using an Ubuntu 20.04 ami. Once launched, we used Ansible to install docker and docker-compose on all three instances using the bash scripts [get-docker.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/get-docker.sh) and [get-compose.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/get-compose.sh). After successful installation on all instances, I created a new swarm on one instance then joined the other two instances to the swarm as workers. Then I promoted the two workers to managers of the swarm, and using a few docker commands we install a wordpress service that is running/contained/load-balanced across all three swarm containers. The wordpress website is accessable from any of the three publicly accessible ip addresses. 

---
### `Create Security Group and Add Rules`
---
We first needed to create a new security group within AWS then define some networking rules that apply to this security group. \
`aws ec2 create-security-group --group-name 480Swarm --description "Courtesy of AWS CLI" ` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 80 --cidr <public ip network w/24>` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 22 --cidr 0.0.0.0/0` 

Later (once Docker and Docker-Compose are installed) we add these to the group as well.
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 2377 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 3306 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 7946 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 7946 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 4789 --source-group 480Swarm` \

Port Meanings:
* `2377 / TCP` - This port is how Docker Swarm nodes communicate with one another
* `4789 / UDP` - This port enables overlay network traffic in Docker
* `7946 / BOTH` - These ports (TCP and UDP) are how the Docker Swarm nodes can discover one another
* `3306 / TCP` - This port is to allow MYSQL

---
### `Deploy 3 AWS Instances with AWS CLI`
---
This is the dry-run command to deploy the three Ubuntu 20.04 EC2 instances using AWS CLI \
`aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 3 --subnet-id subnet-cb58d8ea --key-name aws-deployer-480 --security-group-ids sg-01407fcf375639121 --dry-run` 

Deploy the boxes if no errors are thrown \
`aws ec2 run-instances --image-id ami-0885b1f6bd170450c --instance-type t2.micro --count 3 --subnet-id subnet-cb58d8ea --key-name aws-deployer-480 --security-group-ids sg-01407fcf375639121`

---
### `Docker Install with Ansible`
---
Once my three instances were up and running, I grabbed their three public DNS addresses using \
`aws ec2 describe-instances --query 'Reservations[].Instances[].PublicDnsName' `

I copied the three public DNS names and pasted them into an ansible inventory file called [docker_swarm.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/docker_swarm.txt) underneath the [swarm] group. I also created a [swarm:vars] called ansible_user and set it equal to "ubuntu" so I don't need to specify the user in the command. 

I then tested that connectivity was working properly with an ansible ping \
`ansible -m ping -i docker_swarm.txt swarm`

With this working, I ran an ansible playbook called [install-docker.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/install-docker.yml) against this inventory file to install docker and docker-compose. This playbook uses the two bash scripts called [get-docker.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/docker/get-docker.sh) and [get-compose.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/files/docker/get-compose.sh). It also adds the user "ubuntu" to the "docker" group. \
`ansible-playbook -i docker_swarm.txt install-docker.yml`

After successful ansible playbook, double check that docker and docker-compose were successfully installed \
`ansible -i docker_swarm.txt swarm -a "docker version" ` \
`ansible -i docker_swarm.txt swarm -a "docker-compose version" ` 

With this working properly, now we want to grab the internal IP addresses of the three instances and add them to our inventory file. We grabbed these internal addresses by running a command through ansible that curls the local hostnames of each box. The local hostnames contain a variant of the local IP address. \
`ansible -i docker_swarm.txt swarm -m command -a "curl -s http://169.254.169.254/latest/meta-data/local-hostname" `

---
### `Create Swarm and Join Instances`
---
The first step in creating a Docker Swarm is picking which box you want to essentially be the master box (at least at the beginning). Once this is chosen, connect to the box and run the command \
`docker swarm init`

This command should initialize a Swarm for you, set the box as the Swarm manager, and present you with a command to type on other boxes to join them to this Swarm. The command should look something like \
`docker swarm join --token <lots of gibberish> <ip address of swarm master:2377>`

I ran this command on the other two instances I had running and they were successfully joined to the Swarm as workers.

To confirm that all went well, go back to the swarm master and run the command \
`docker node ls`

This should present you with a list of all the boxes successful joined to the swarm including their hostnames, status, and manager status. This indicates that the swarm is working properly and all nodes can communicate with one another.

In our case, we wanted all the swarm nodes to have manager status, not just the swarm leader. From the swarm leader, run the command(s) \
`docker node update <hostname> --role manager` \
`docker node ls`

Now all nodes in the docker swarm should have Manager status either Leader or Reachable.

---
### `Install Services to the Swarm`
---
Now we want to create a docker overlay network, followed with the creation of two docker services placed on this overlay network (mysql database and wordpress). \
`docker network create --driver overlay 480-Overlay` \
`docker network ls`

Then we want to create the MySQL database service \
`docker service create --name wordpress_db --network 480-Overlay -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD=password mysql:5.7`

Then we want to create the Wordpress service \
`docker service create --name wordpress --network 480-Overlay -e WORDPRESS_DB_HOST=wordpress_db:3306 -e WORDPRESS_DB_USER=wordpress -e WORDPRESS_DB_PASSWORD=password -e WORDPRESS_DB_NAME=wordpress -p 80:80 wordpress:latest`

Inspect what was just created \
`docker service ls` \
`docker service ps wordpress` inspect this service and see where it is running \
`docker service ps wordpress_db` inspect this service and see where it is running 

For me, this showed that the wordpress server was running on my swarm leader and my database server was running on one of the swarm managers. It is a sort of load-balancing for the website as a whole. The cool thing is that the wordpress server is accessible from a browser using public addresses of ANY of the members of the Swarm, not just the one that the wordpress server is actually "running" on.

---
### This is the end of Milestone 13 and the end of the class SYS480 - Advanced Topics in Systems Administration and IT Infrastructure
---