---
# **`Milestone 10`**
---
### `Overview`
---
##### Familiarize with AWS and AWS CLI. Deploy and configure an instance using AWS CLI, configure a security group, and then use Ansible to install and start NGINX. General steps to this process will be laid out below
* Create a set of SSH keys which will be associated with the AWS session
* Install and configure AWS CLI on Ubuntu 20.04
* 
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
### Use AWS CLI to push key-pair created earlier to AWS
---
You can test this (and any other command with AWS) using the `--dry-run` flag \
`aws ec2 import-key-pair --key-name "key-name" --public-key-material fileb://~/.ssh/"key-name".pub --dry-run` 

The above command is what is used to push a public key to AWS using AWS CLI, to actually run it simply remove the --dry-run \
`aws ec2 import-key-pair --key-name "key-name" --public-key-material fileb://~/.ssh/"key-name".pub` 

If this does not work properly, consult the official AWS documentation linked [here](https://docs.aws.amazon.com/cli/latest/reference/ec2/import-key-pair.html).

---
