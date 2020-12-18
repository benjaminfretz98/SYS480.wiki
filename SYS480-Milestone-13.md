---
# **`Milestone 13`**
---
### `Overview`
---
This milestone we learned the basics of Docker Swarm. We used AWS as the environment to deploy our swarm in. First we created a new security group in AWS called 480Swarm, and enabled numerous ports necessary for the swarm to function properly. I then launched 3 AWS EC2 instances using an Ubuntu 20.04 ami. Once launched, we used Ansible to install docker and docker-compose on all three instances using the bash scripts [get-docker.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/get-docker.sh) and [get-compose.sh](https://github.com/benjaminfretz98/SYS480/blob/master/480/docker/get-compose.sh). After successful installation on all instances, I created a new swarm on one instance then joined the other two instances to the swarm as workers. Then I promoted the two workers to managers of the swarm, and using a few docker commands we install a wordpress service that is running/contained/load-balanced across all three swarm containers. The wordpress website is accessable from any of the three publicly accessible ip addresses. 

---
### `Create Security Group and Add Rules`
---
We first needed to create a new security group within AWS then define some networking rules that apply to this security group.
`aws ec2 create-security-group --group-name 480Swarm --description "Courtesy of AWS CLI" ` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 80 --cidr <public ip network address w /24 cidr>` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 22 --cidr 0.0.0.0/0` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 2377 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 3306 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol tcp --port 7946 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 7946 --source-group 480Swarm` \
`aws ec2 authorize-security-group-ingress --group-name 480Swarm --protocol udp --port 4798 --source-group 480Swarm` \


---
### `Deploy 3 AWS Instances with AWS CLI`
---

---
### `Docker Install with Ansible`
---

---
### `Create Swarm and Join Instances`
---

---
### `Install Services to the Swarm`
---
