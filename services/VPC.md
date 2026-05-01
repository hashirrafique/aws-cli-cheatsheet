# 🌐 VPC — Virtual Private Cloud

> Create isolated virtual networks to host your AWS resources.

---

## 📋 Table of Contents
- [Create VPC](#create-vpc)
- [Subnets](#subnets)
- [Internet Gateway](#internet-gateway)
- [Route Tables](#route-tables)
- [NAT Gateway](#nat-gateway)

---

## Create VPC

```bash
# Create a VPC with CIDR block
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC}]'

# List all VPCs
aws ec2 describe-vpcs

# Enable DNS hostnames (needed for public EC2)
aws ec2 modify-vpc-attribute \
  --vpc-id <vpc-id> \
  --enable-dns-hostnames

# Delete a VPC
aws ec2 delete-vpc --vpc-id <vpc-id>
```

---

## Subnets

```bash
# Create a public subnet
aws ec2 create-subnet \
  --vpc-id <vpc-id> \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PublicSubnet}]'

# Create a private subnet
aws ec2 create-subnet \
  --vpc-id <vpc-id> \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PrivateSubnet}]'

# Enable auto-assign public IP on subnet
aws ec2 modify-subnet-attribute \
  --subnet-id <subnet-id> \
  --map-public-ip-on-launch

# List all subnets
aws ec2 describe-subnets

# Delete a subnet
aws ec2 delete-subnet --subnet-id <subnet-id>
```

---

## Internet Gateway

```bash
# Create an Internet Gateway
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=MyIGW}]'

# Attach IGW to VPC
aws ec2 attach-internet-gateway \
  --internet-gateway-id <igw-id> \
  --vpc-id <vpc-id>

# List Internet Gateways
aws ec2 describe-internet-gateways

# Detach and delete IGW
aws ec2 detach-internet-gateway --internet-gateway-id <igw-id> --vpc-id <vpc-id>
aws ec2 delete-internet-gateway --internet-gateway-id <igw-id>
```

---

## Route Tables

```bash
# Create a route table
aws ec2 create-route-table \
  --vpc-id <vpc-id> \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=PublicRT}]'

# Add route to Internet (for public subnet)
aws ec2 create-route \
  --route-table-id <rtb-id> \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id <igw-id>

# Associate route table with a subnet
aws ec2 associate-route-table \
  --route-table-id <rtb-id> \
  --subnet-id <subnet-id>

# List route tables
aws ec2 describe-route-tables

# Delete route table
aws ec2 delete-route-table --route-table-id <rtb-id>
```

---

## NAT Gateway

```bash
# Create an Elastic IP for NAT Gateway
aws ec2 allocate-address --domain vpc

# Create NAT Gateway (in public subnet)
aws ec2 create-nat-gateway \
  --subnet-id <public-subnet-id> \
  --allocation-id <eipalloc-id> \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=MyNAT}]'

# Wait for NAT gateway to be available
aws ec2 wait nat-gateway-available --nat-gateway-ids <nat-gateway-id>

# Add route from private subnet through NAT
aws ec2 create-route \
  --route-table-id <private-rtb-id> \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id <nat-gateway-id>

# Delete NAT Gateway
aws ec2 delete-nat-gateway --nat-gateway-id <nat-gateway-id>
```
