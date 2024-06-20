Create a deployment of an EC2 instance using terraform with specific parameters
* T2.micro
* London region
* Access to SSH and RDP from a single IP address
* Address to https from anywhere

* Steps:
* create a VPC
* Create an IGW
* Create a custom route table
* Create a subnet
* Associate the subnet with the RT
* Create a SG
