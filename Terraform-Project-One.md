Create a deployment of an EC2 instance using terraform with specific parameters
T2.micro
London region
Access to SSH and RDP from a single IP address
Address to https from anywhere

Steps:
1-create a VPC
2- Create an IGW
3-create a custom route table
4-Create a subnet
5-Associate the subnet with the RT
6-Create a SG


#Create a VPC
resource "aws_vpc" "chiella-vpc" {
  cidr_block       = var.cidr
  instance_tenancy = var.instance_tenancy
  enable_dns_hostnames = var.enable_dns_hostnames
  enable_dns_support = var.enable_dns_support
  tags = var.tags
}

# Create IGW
resource "aws_internet_gateway" "chiella-igw" {
  vpc_id = aws_vpc.chiella-vpc.id

  tags = {
    Name = "chiella-IGW"
    Environmnet = "Devops"
  }
}
# Create a public route table
resource "aws_route_table" "chiella-RT" {
  vpc_id = aws_vpc.chiella-vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.chiella-igw.id
  }

 /*  route {
    ipv6_cidr_block        = "::/0"
    egress_only_gateway_id = aws_egress_only_internet_gateway.chiella-igw.id
  } */

  tags = {
    Name = "chiella-RT"
    Environmnet = "Devops"
  }
}
# Create a public subnet in eu-west-2
resource "aws_subnet" "chiella-SN" {
  vpc_id     = aws_vpc.chiella-vpc.id
  availability_zone = "eu-west-2a"
  cidr_block = "10.0.1.0/24"

  tags = {
    Name = "chiella-SN"
    Environmnet = "Devops"
  }
}

# Associate the subnet with the RT
resource "aws_route_table_association" "a" {
  subnet_id      = aws_subnet.chiella-SN.id
  route_table_id = aws_route_table.chiella-RT.id
}

# Create a SG
resource "aws_security_group" "chiella-pub-sg" {
  name        = "chiella-pub-sg"
  description = "Access to SSH and RDP from a single IP address & https from anywhere"
  vpc_id      = aws_vpc.chiella-vpc.id
    ingress {
    from_port        = 22
    to_port          = 22
    protocol         = "tcp"
    cidr_blocks      = ["198.120.125.10/32"]
    #ipv6_cidr_blocks = ["::/0"]
  }
    ingress {
    from_port        = 3389
    to_port          = 3389
    protocol         = "tcp"
    cidr_blocks      = ["198.120.125.10/32"]
    #ipv6_cidr_blocks = ["::/0"]
  }
    ingress {
    from_port        = 443
    to_port          = 443
    protocol         = "tcp"
    cidr_blocks      = ["0.0.0.0/0"]
    #ipv6_cidr_blocks = ["::/0"]
  }
    egress {
    from_port        = 0
    to_port          = 0
    protocol         = "-1"
    cidr_blocks      = ["0.0.0.0/0"]
    #ipv6_cidr_blocks = ["::/0"]
  }

  tags = {
    Name = "chiella-pub-sg"
    Environmnet = "Devops"
  }
}

# Create a network interface with an IP in the subnet that was created in step 4

resource "aws_network_interface" "chiella-ENI" {
  subnet_id       = aws_subnet.chiella-SN.id
  private_ips     = ["10.0.1.5"]
  security_groups = [aws_security_group.chiella-pub-sg.id]

  /* attachment {
    instance     = aws_instance.test.id
    device_index = 1
  } */
}

# Assign an elastic IP to the interface created in step 7

resource "aws_eip" "chiella-eip1" {
  domain                    = "vpc"
  network_interface         = aws_network_interface.chiella-ENI.id
  associate_with_private_ip = "10.0.1.5"

  depends_on = [aws_internet_gateway.chiella-igw]
}

# Launch an EC2 instance.
resource "aws_instance" "chiella-server" {
  ami           = "ami-09627c82937ccdd6d" # us-west-2
  instance_type = "t2.micro"
  key_name = "london-kp"

  network_interface {
    network_interface_id = aws_network_interface.chiella-ENI.id
    device_index         = 0
  }
  root_block_device {
    volume_size = 12
  }
}
# Create a keypair
resource "aws_key_pair" "deployer" {
  key_name   = "london-kp"
  public_key = "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQD3F6tyPEFEzV0LX3X8BsXdMsQz1x2cEikKDEY0aIj41qgxMCP/iteneqXSIFZBp5vizPvaoIR3Um9xK7PGoW8giupGn+EPuxIA4cDM4vzOqOkiMPhz5XK0whEjkVzTo4+S0puvDZuwIsdiW9mxhJc7tgBNL0cYlWSYVkz4G/fslNfRPW5mYAM49f4fhtxPb5ok4Q2Lg9dPKVHO/Bgeu5woMc7RY0p1ej6D4CKFE6lymSDJpW0YHX/wqE9+cfEauh7xZcG0q9t2ta6F6fmX0agvpFyZo8aFbXeUBr7osSCJNgvavWbM/06niWrOvYX2xwWdhXmXSrbX8ZbabVohBK41 bemnjichiella@yahoo.com"
}