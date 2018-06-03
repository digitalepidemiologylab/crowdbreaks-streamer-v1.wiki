# Overview
Build the following components:
* EC2 instance (VPC in a public subnet)
* AWS ES service (public)

# EC 2
Build EC2 instance following [this tutorial](https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/getting-started-ipv4.html). This involves creating a VPC, a security group (allow port 80, 433 and 22) and finally an EC2 instance (Ubuntu 16.04, t2-small, 8GB EBS). Once up and running attach an Elastic IP to the instance. Then set up SSH config on your local machine under `~/.ssh/config (make sure the pem file is in the same directory):
```
host crowdbreaks-stg
  Hostname ec2-35-156-108-149.eu-central-1.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/crowdbreaks-stg.pem
  ForwardX11 yes
  ForwardX11Trusted yes
```
Then SSH using `ssh crowdbreaks-stg`. On the new machine it's a good idea to run
```
sudo apt-get update
sudo locale-gen en_US.UTF-8
```

# Elasticsearch service
Minimum requirement: t2.small, 2 instances, endpoint: internet. Access policy by signed requests through IAM user. [Set up AWS Cognito for Kibana access](https://github.com/salathegroup/crowdbreaks-flask-api/wiki/Set-up-AWS-Cognito-for-Kibana).
