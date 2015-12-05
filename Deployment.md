# Amazon Linux

_Current as of Amazon Linux AMI release 2015.09_

The best way to deploy is from an existing Amazon Linux EC2 instance. If you're using your own computer, then it needs to have Java and the EC2 CLI tools installed.  See the [EC2 Command Line reference](http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/set-up-ec2-cli-linux.html) for instructions.

The *deploy* script will create the EC2 game instances and provision them.  Before you run it, you need to gather some AWS account information:

* Name of a file containing an AWS keypair.
* ID of a security group that allows SSH
* ID of a VPC and subnet within that VPC

It is easier to deploy from an existing EC2 instance that has the EC2 CLI tools and dependencies already installed. If you're using your own computer, then it needs to have Java and the EC2 CLI tools installed.  See the [EC2 Command Line reference](http://docs.aws.amazon.com/AWSEC2/latest/CommandLineReference/set-up-ec2-cli-linux.html) for instructions.

These instructions assume you are deploying from an Amazon Linux 2015.03 (or later) instance.  (Note that gcc and its dependencies will be installed/updated.)

1. Unpack/clone the ru-game git repo
1. cd ru-game
1. cp ec2.cfg.template ec2.cfg
1. Edit ec2.cfg
  1. Set the KEY variable to the base file name of your AWS keypair.
  1. Set the SG variable to the Security Group ID.
  1. Set the VPC and SUBNET variables.
1. ./deploy

