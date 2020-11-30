---
# **`Milestone 10`**
---
### `Overview`
---
##### Familiarize with AWS and AWS CLI. Deploy and configure an instance using AWS CLI, configure a security group, and then use Ansible to install and start NGINX. General steps to this process will be laid out below
* Install and configure AWS CLI on Ubuntu 20.04
* Deploy EC2 instance using AWS CLI
* Use Ansible to install and start the NGINX package to the new instance
---
### `Creating SSH keys`
---
To create SSH keys type the following command below: 

`ssh-keygen -t rsa -C "key-name" -f ~/.ssh/"key-name" `

---
### `Installing AWS-CLI and its dependencies on Ubuntu 20.04`
---
Type the following commands to install then test AWS-CLI installation. 

`sudo apt install python3-pip` \
`sudo pip3 install boto boto3 awscli` \
`aws --version`

---
### `Configure AWS CLI client`
---
Once AWS CLI is installed on the box, it is important to save your AWS CLI account credentials to Ubuntu 20.04 box under a directory called `.aws/` located at the root of whatever account you will be using AWS CLI from. The AWS CLI account credentials when using AWS Educate can be found here. ![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/aws1.JPG)
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/aws2.JPG)

Copy the information displayed after clicking "Show", and paste it into a file called `.aws/credentials`. \
**Once this is done, the next step is to configure the client using this newly set information.** \
`aws configure` \
`AWS Access Key ID: [Enter]` (contained in the credentials file) \
`AWS Secret Access Key: [Enter]` (contained in the credentials file) \
`Default region name: us-east-1` \
This is where you can find your default region name. \
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/aws3.JPG) \
`Default output format: json` 

Once this is complete, there should be a newly created file contained within the .aws directory called "config". It should contain the region and output values entered above. \
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/aws4.JPG)

Test that AWS CLI client has been configured properly with the following command \
`aws sts get-caller-identity`

---
### `Use AWS CLI to push key-pair created earlier to AWS`
---
You can test this (and any other command with AWS) using the `--dry-run` flag \
`aws ec2 import-key-pair --key-name "key-name" --public-key-material fileb://~/.ssh/"key-name".pub --dry-run` 

The above command is what is used to push a public key to AWS using AWS CLI, to actually run it simply remove the --dry-run \
`aws ec2 import-key-pair --key-name "key-name" --public-key-material fileb://~/.ssh/"key-name".pub` 

If this does not work properly, consult the official AWS documentation linked [here](https://docs.aws.amazon.com/cli/latest/reference/ec2/import-key-pair.html).

---
### `Use AWS CLI to create an AWS Security Group`
---
This is also one command \
`aws ec2 create-security-group --group-name 480SecurityGroup --description "Courtesy of AWS-CLI" --dry-run`

Run it for real \
`aws ec2 create-security-group --group-name 480SecurityGroup --description "Courtesy of AWS-CLI" `

---
### `Create rules within the new Security Group using the function "authorize-security-group-ingress" `
---
Create rules allowing inbound traffic on ports 22 and 443 (and later on port 80) \
`aws ec2 authorize-security-group-ingress --group-id (Security Group ID for 480SecurityGroup) --protocol tcp --port 443 --cidr 0.0.0.0/0` \
`aws ec2 authorize-security-group-ingress --group-id (Security Group ID for 480SecurityGroup) --protocol tcp --port 22 --cidr 0.0.0.0/0` \
`aws ec2 authorize-security-group-ingress --group-id (Security Group ID for 480SecurityGroup) --protocol tcp --port 80 --cidr 0.0.0.0/0`

---
### `View information about existing VPC (won't always be one, AWSEducate already had a large VPC provisioned for the school)`
---
`aws ec2 describe-vpcs` \
`aws ec2 describe-subnets` (Grab the "SubnetID" and "VpcId" values you want to use when deploying the EC2 AWS instance to in the next step)

---
### `Launch an EC2 Instance using the AWS CLI`
---
First, pick the AMI (Amazon Machine Image). In this case we chose an Ubuntu 20.04 LTS FREE tier AMI (`ami-0885b1f6bd170450c`). You can find the AMI from the AWS Create an Instance webpage.

To launch the instance, run the following command \
![](https://github.com/benjaminfretz98/SYS480/blob/master/Screenshots/aws5.JPG) \
`--image-id` utilizes the AMI value grabbed above \
`--instance-type` specifies... the instance type \
`--count` specifies the number of instances to deploy \
`--subnet-id` utilizes the SubnetID grabbed above \
`--key-name` utilizes the "Key-Name" referenced throughout this milestone, the one that was imported into AWS \
`--security-group-ids` specifies the security group that will control this instance \
**This should succeed and a new instance should be viewable under your AWS EC2 instances dashboard**

---
### `Grab AWS instances information including public DNS address`
---
`aws ec2 describe-instances` \
This will display an array of arrays containing various pieces of information about your EC2 instances

To query a specific array value within this use the `--query` flag \
`aws ec2 describe-instances --query 'Reservations[].Instances[].PublicDnsName' `

---
### `Test SSH capabilities using public DNS name`
---
`ssh -i .ssh/"Key-Name" ubuntu@ec2-18-207-226-114.compute-1.amazonaws.com`

---
### `Ansible with AWS`
---
* I created this [ansible_aws.txt](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/ansible_aws.txt) inventory file containing the ec2 instance public dns name:
* I created this [nginx.yml](https://github.com/benjaminfretz98/SYS480/blob/master/480/ansible/nginx.yml) playbook to install NGINX on Ubuntu 20.04

The first ansible command I tested using my inventory file was the ansible ping \
`ansible -m ping -i ansible_aws.txt aws` 

This worked, so then I ran the playbook installing and starting NGINX \
`ansible-playbook -i ansible_aws.txt nginx.yml`

Test that this was successful by running a curl against the new webpage \
`curl http://ec2-18.207.226.114.compute-1.amazonaws.com | grep -i Welcome`

*If it is inaccessible make sure you created the security group rule allowing traffic on tcp/80.*

**This is the end of Milestone 10**

---
