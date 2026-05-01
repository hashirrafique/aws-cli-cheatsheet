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
# Create a VPC — your own private isolated network inside AWS
# --cidr-block 10.0.0.0/16: IP address range (65,536 IPs available)
aws ec2 create-vpc \
  --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=MyVPC}]'

# List all VPCs in your account (includes the default VPC)
aws ec2 describe-vpcs

# Enable DNS hostnames so EC2 instances get public DNS names
# Required for public-facing EC2 instances
aws ec2 modify-vpc-attribute \
  --vpc-id <vpc-id> \
  --enable-dns-hostnames

# Delete a VPC (must delete all resources inside it first)
aws ec2 delete-vpc --vpc-id <vpc-id>
```

---

## Subnets

```bash
# Create a PUBLIC subnet — resources here CAN reach the internet
# --cidr-block 10.0.1.0/24: gives 256 IPs in this subnet
# --availability-zone: physically where the subnet lives (e.g. us-east-1a)
aws ec2 create-subnet \
  --vpc-id <vpc-id> \
  --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PublicSubnet}]'

# Create a PRIVATE subnet — resources here CANNOT directly reach the internet
# Used for databases, backend servers (more secure)
aws ec2 create-subnet \
  --vpc-id <vpc-id> \
  --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1b \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=PrivateSubnet}]'

# Make EC2 instances in this subnet get a public IP automatically on launch
aws ec2 modify-subnet-attribute \
  --subnet-id <subnet-id> \
  --map-public-ip-on-launch

# List all subnets and their CIDR blocks
aws ec2 describe-subnets

# Delete a subnet (must be empty — no resources using it)
aws ec2 delete-subnet --subnet-id <subnet-id>
```

---

## Internet Gateway

```bash
# Create an Internet Gateway (IGW) — the door between your VPC and the internet
aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=MyIGW}]'

# Attach the IGW to your VPC (one IGW per VPC)
aws ec2 attach-internet-gateway \
  --internet-gateway-id <igw-id> \
  --vpc-id <vpc-id>

# List all Internet Gateways and which VPC they're attached to
aws ec2 describe-internet-gateways

# Detach IGW from VPC, then delete it
aws ec2 detach-internet-gateway --internet-gateway-id <igw-id> --vpc-id <vpc-id>
aws ec2 delete-internet-gateway --internet-gateway-id <igw-id>
```

---

## Route Tables

```bash
# Create a route table — a list of rules that direct network traffic
aws ec2 create-route-table \
  --vpc-id <vpc-id> \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=PublicRT}]'

# Add a route: "send all internet traffic (0.0.0.0/0) through the Internet Gateway"
# This is what makes a subnet truly "public"
aws ec2 create-route \
  --route-table-id <rtb-id> \
  --destination-cidr-block 0.0.0.0/0 \
  --gateway-id <igw-id>

# Link/associate the route table to a specific subnet
# Now traffic from that subnet follows these routing rules
aws ec2 associate-route-table \
  --route-table-id <rtb-id> \
  --subnet-id <subnet-id>

# List all route tables and their routes
aws ec2 describe-route-tables

# Delete a route table (must be disassociated from subnets first)
aws ec2 delete-route-table --route-table-id <rtb-id>
```

---

## NAT Gateway

```bash
# Step 1: Allocate an Elastic IP for the NAT Gateway
aws ec2 allocate-address --domain vpc

# Create a NAT Gateway in a PUBLIC subnet
# NAT allows private subnet instances to access the internet (outbound only)
# e.g., EC2 in private subnet can download packages, but is NOT reachable from internet
aws ec2 create-nat-gateway \
  --subnet-id <public-subnet-id> \
  --allocation-id <eipalloc-id> \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=MyNAT}]'

# Wait until NAT Gateway is ready before routing traffic through it
aws ec2 wait nat-gateway-available --nat-gateway-ids <nat-gateway-id>

# Add a route in the PRIVATE subnet's route table:
# "Send all internet traffic from private subnet through the NAT Gateway"
aws ec2 create-route \
  --route-table-id <private-rtb-id> \
  --destination-cidr-block 0.0.0.0/0 \
  --nat-gateway-id <nat-gateway-id>

# Delete NAT Gateway (also release the Elastic IP to stop charges)
aws ec2 delete-nat-gateway --nat-gateway-id <nat-gateway-id>
```
