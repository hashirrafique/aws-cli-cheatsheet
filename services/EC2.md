# 🖥️ EC2 — Elastic Compute Cloud

> Create and manage virtual servers on AWS.

---

## 📋 Table of Contents
- [List & Describe](#list--describe)
- [Key Pairs](#key-pairs)
- [Security Groups](#security-groups)
- [Launch Instance](#launch-instance)
- [Start / Stop / Terminate](#start--stop--terminate)
- [Elastic IPs](#elastic-ips)
- [AMIs (Snapshots)](#amis-snapshots)

---

## List & Describe

```bash
# List all EC2 instances
aws ec2 describe-instances

# List instances with a readable table
aws ec2 describe-instances --output table

# List only running instances
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,PublicIpAddress,State.Name]" \
  --output table

# Describe a specific instance
aws ec2 describe-instances --instance-ids <instance-id>

# List available AMIs (Amazon Linux 2)
aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
  --query "sort_by(Images, &CreationDate)[-1].ImageId" \
  --output text
```

---

## Key Pairs

```bash
# Create a new key pair (saves .pem file locally)
aws ec2 create-key-pair \
  --key-name <my-key-pair> \
  --query "KeyMaterial" \
  --output text > <my-key-pair>.pem

# Set correct permissions on the key file
chmod 400 <my-key-pair>.pem

# List all key pairs
aws ec2 describe-key-pairs

# Delete a key pair
aws ec2 delete-key-pair --key-name <my-key-pair>
```

---

## Security Groups

```bash
# Create a security group
aws ec2 create-security-group \
  --group-name <my-sg> \
  --description "My Security Group" \
  --vpc-id <vpc-id>

# Allow SSH (port 22) from anywhere
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0

# Allow HTTP (port 80) from anywhere
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Allow HTTPS (port 443)
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0

# List security groups
aws ec2 describe-security-groups

# Delete a security group
aws ec2 delete-security-group --group-id <sg-id>
```

---

## Launch Instance

```bash
# Launch a t2.micro instance (Free Tier)
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name <my-key-pair> \
  --security-group-ids <sg-id> \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyServer}]'

# Launch with a custom user data script (runs on boot)
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name <my-key-pair> \
  --security-group-ids <sg-id> \
  --user-data file://user-data.sh \
  --count 1

# Launch instance in a specific subnet
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name <my-key-pair> \
  --subnet-id <subnet-id> \
  --security-group-ids <sg-id> \
  --count 1
```

---

## Start / Stop / Terminate

```bash
# Start a stopped instance
aws ec2 start-instances --instance-ids <instance-id>

# Stop a running instance
aws ec2 stop-instances --instance-ids <instance-id>

# Reboot an instance
aws ec2 reboot-instances --instance-ids <instance-id>

# Terminate (permanently delete) an instance
aws ec2 terminate-instances --instance-ids <instance-id>

# Wait until instance is running
aws ec2 wait instance-running --instance-ids <instance-id>
```

---

## Elastic IPs

```bash
# Allocate a new Elastic IP
aws ec2 allocate-address --domain vpc

# Associate Elastic IP with an instance
aws ec2 associate-address \
  --instance-id <instance-id> \
  --allocation-id <eipalloc-id>

# Disassociate Elastic IP
aws ec2 disassociate-address --association-id <eipassoc-id>

# Release (delete) an Elastic IP
aws ec2 release-address --allocation-id <eipalloc-id>
```

---

## AMIs (Snapshots)

```bash
# Create an AMI from a running instance
aws ec2 create-image \
  --instance-id <instance-id> \
  --name "MyServer-AMI-$(date +%Y%m%d)" \
  --no-reboot

# List your custom AMIs
aws ec2 describe-images --owners self

# Deregister (delete) an AMI
aws ec2 deregister-image --image-id <ami-id>
```

---

## 🔗 SSH Into Your Instance

```bash
ssh -i <my-key-pair>.pem ec2-user@<public-ip>
# For Ubuntu AMIs use: ubuntu@<public-ip>
```
