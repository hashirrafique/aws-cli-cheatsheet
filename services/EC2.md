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
# List ALL EC2 instances in your account (returns full JSON details)
aws ec2 describe-instances

# Same as above but formatted as a readable table in terminal
aws ec2 describe-instances --output table

# List ONLY instances that are currently running
# --filters: filter by instance state
# --query: pick only specific fields (InstanceId, Type, IP, State)
aws ec2 describe-instances \
  --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,PublicIpAddress,State.Name]" \
  --output table

# Describe a single specific instance by its ID
aws ec2 describe-instances --instance-ids <instance-id>

# Find the latest Amazon Linux 2 AMI ID automatically
# --owners amazon: only show official Amazon-owned images
# sort_by + [-1]: picks the newest one
aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=amzn2-ami-hvm-*-x86_64-gp2" \
  --query "sort_by(Images, &CreationDate)[-1].ImageId" \
  --output text
```

---

## Key Pairs

```bash
# Create a new key pair and SAVE the private key (.pem file) locally
# The private key is only shown ONCE — save it immediately!
aws ec2 create-key-pair \
  --key-name <my-key-pair> \
  --query "KeyMaterial" \
  --output text > <my-key-pair>.pem

# Set correct permissions — SSH requires the key file to be private
chmod 400 <my-key-pair>.pem

# List all key pairs stored in AWS (just the names, not the private keys)
aws ec2 describe-key-pairs

# Delete a key pair from AWS (does NOT delete your local .pem file)
aws ec2 delete-key-pair --key-name <my-key-pair>
```

---

## Security Groups

```bash
# Create a new security group (firewall rules container)
# --vpc-id: which VPC this security group belongs to
aws ec2 create-security-group \
  --group-name <my-sg> \
  --description "My Security Group" \
  --vpc-id <vpc-id>

# Allow inbound SSH (port 22) from anywhere on the internet
# --protocol tcp: TCP protocol
# --port 22: SSH port
# --cidr 0.0.0.0/0: from ANY IP address (use your IP for better security)
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 22 \
  --cidr 0.0.0.0/0

# Allow inbound HTTP traffic (port 80) from anywhere
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0

# Allow inbound HTTPS traffic (port 443) from anywhere
aws ec2 authorize-security-group-ingress \
  --group-id <sg-id> \
  --protocol tcp \
  --port 443 \
  --cidr 0.0.0.0/0

# List all security groups with their rules
aws ec2 describe-security-groups

# Delete a security group (cannot delete if still attached to instances)
aws ec2 delete-security-group --group-id <sg-id>
```

---

## Launch Instance

```bash
# Launch a FREE TIER eligible t2.micro instance
# --image-id: the AMI (operating system image) to use
# --instance-type t2.micro: cheapest type, 1 vCPU, 1GB RAM
# --key-name: which SSH key pair to use for login
# --security-group-ids: which firewall rules to apply
# --count 1: launch exactly 1 instance
# --tag-specifications: give the server a name tag
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name <my-key-pair> \
  --security-group-ids <sg-id> \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=MyServer}]'

# Launch with a user-data script that runs AUTOMATICALLY on first boot
# Useful for installing packages, configuring server on startup
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --instance-type t2.micro \
  --key-name <my-key-pair> \
  --security-group-ids <sg-id> \
  --user-data file://user-data.sh \
  --count 1

# Launch in a specific subnet (to control which network/availability zone)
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
# Start a previously STOPPED instance (resumes billing for compute)
aws ec2 start-instances --instance-ids <instance-id>

# Stop a running instance (stops compute billing, storage still billed)
aws ec2 stop-instances --instance-ids <instance-id>

# Reboot an instance (like restarting a computer — data is preserved)
aws ec2 reboot-instances --instance-ids <instance-id>

# PERMANENTLY DELETE an instance — all data is lost!
aws ec2 terminate-instances --instance-ids <instance-id>

# Wait (block the terminal) until the instance reaches 'running' state
aws ec2 wait instance-running --instance-ids <instance-id>
```

---

## Elastic IPs

```bash
# Allocate a new static/permanent public IP address
# --domain vpc: required for use with VPC (modern AWS)
aws ec2 allocate-address --domain vpc

# Attach the Elastic IP to a specific EC2 instance
# --allocation-id: the ID of the Elastic IP you just created
aws ec2 associate-address \
  --instance-id <instance-id> \
  --allocation-id <eipalloc-id>

# Detach the Elastic IP from an instance (without deleting it)
aws ec2 disassociate-address --association-id <eipassoc-id>

# Delete/release the Elastic IP (stop being charged for it)
aws ec2 release-address --allocation-id <eipalloc-id>
```

---

## AMIs (Snapshots)

```bash
# Create a machine image (snapshot) from a running instance
# --no-reboot: don't stop the instance while taking the snapshot
aws ec2 create-image \
  --instance-id <instance-id> \
  --name "MyServer-AMI-$(date +%Y%m%d)" \
  --no-reboot

# List all AMIs that YOU created (not Amazon's)
aws ec2 describe-images --owners self

# Delete/unregister an AMI (does NOT delete associated snapshots)
aws ec2 deregister-image --image-id <ami-id>
```

---

## 🔗 SSH Into Your Instance

```bash
# Connect to your Amazon Linux / RHEL instance via SSH
# -i: specify the private key file
# ec2-user: default username for Amazon Linux
ssh -i <my-key-pair>.pem ec2-user@<public-ip>

# For Ubuntu-based AMIs, the default user is 'ubuntu'
ssh -i <my-key-pair>.pem ubuntu@<public-ip>
```
