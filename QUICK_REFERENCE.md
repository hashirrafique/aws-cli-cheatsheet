# ⚡ AWS CLI Quick Reference — Most Used Commands

> The 50 most common AWS CLI commands, one per service. Bookmark this page!

---

## 🚀 Setup First

```bash
aws configure                          # Set up your credentials interactively
aws sts get-caller-identity            # Check who you're logged in as
aws configure list                     # View current config
export AWS_DEFAULT_REGION=us-east-1   # Set default region for this terminal session
```

---

## 🖥️ EC2

```bash
# List running instances (readable table)
aws ec2 describe-instances --filters "Name=instance-state-name,Values=running" \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,PublicIpAddress]" --output table

# Launch a free-tier instance
aws ec2 run-instances --image-id ami-0c02fb55956c7d316 --instance-type t2.micro \
  --key-name <my-key> --security-group-ids <sg-id> --count 1

# Stop an instance
aws ec2 stop-instances --instance-ids <instance-id>

# SSH into it
ssh -i <my-key.pem> ec2-user@<public-ip>
```

---

## 🪣 S3

```bash
# List all buckets
aws s3 ls

# Create a bucket
aws s3api create-bucket --bucket <my-bucket> --region us-east-1

# Upload a file
aws s3 cp myfile.txt s3://<my-bucket>/

# Download a file
aws s3 cp s3://<my-bucket>/myfile.txt ./myfile.txt

# List files in bucket
aws s3 ls s3://<my-bucket>

# Delete a file
aws s3 rm s3://<my-bucket>/myfile.txt

# Sync local folder to S3
aws s3 sync ./dist s3://<my-bucket>/ --delete
```

---

## ⚡ Lambda

```bash
# List functions
aws lambda list-functions --query "Functions[*].[FunctionName,Runtime]" --output table

# Invoke and see result
aws lambda invoke --function-name <my-function> --payload '{}' output.json && cat output.json

# Update code (after zipping)
zip function.zip index.js
aws lambda update-function-code --function-name <my-function> --zip-file fileb://function.zip

# View logs
aws logs tail /aws/lambda/<my-function> --follow
```

---

## 🗄️ RDS

```bash
# List databases
aws rds describe-db-instances --query "DBInstances[*].[DBInstanceIdentifier,DBInstanceStatus,Engine]" --output table

# Get connection endpoint
aws rds describe-db-instances --db-instance-identifier <my-db> \
  --query "DBInstances[0].Endpoint.Address" --output text

# Create a snapshot/backup right now
aws rds create-db-snapshot --db-instance-identifier <my-db> \
  --db-snapshot-identifier backup-$(date +%Y%m%d)
```

---

## 🗃️ DynamoDB

```bash
# List tables
aws dynamodb list-tables

# Insert an item
aws dynamodb put-item --table-name Users \
  --item '{"UserId":{"S":"001"},"Name":{"S":"John"}}'

# Get an item
aws dynamodb get-item --table-name Users \
  --key '{"UserId":{"S":"001"}}'

# Scan (list all items)
aws dynamodb scan --table-name Users
```

---

## 🌐 VPC

```bash
# List all VPCs
aws ec2 describe-vpcs --query "Vpcs[*].[VpcId,CidrBlock,IsDefault]" --output table

# List subnets
aws ec2 describe-subnets --query "Subnets[*].[SubnetId,CidrBlock,AvailabilityZone]" --output table

# List security groups
aws ec2 describe-security-groups --query "SecurityGroups[*].[GroupId,GroupName]" --output table
```

---

## 🔐 IAM

```bash
# List users
aws iam list-users --query "Users[*].[UserName,CreateDate]" --output table

# List roles
aws iam list-roles --query "Roles[*].[RoleName]" --output table

# Check current user permissions
aws iam get-user

# Create access keys for a user
aws iam create-access-key --user-name <username>
```

---

## 📊 CloudWatch

```bash
# View recent Lambda logs
aws logs tail /aws/lambda/<my-function> --follow

# List alarms that are currently in ALARM state
aws cloudwatch describe-alarms --state-value ALARM \
  --query "MetricAlarms[*].[AlarmName,StateValue]" --output table
```

---

## 🔔 SNS

```bash
# List topics
aws sns list-topics

# Send a quick test notification
aws sns publish \
  --topic-arn <topic-arn> \
  --message "Test message" \
  --subject "Test"
```

---

## 📨 SQS

```bash
# List queues
aws sqs list-queues

# Send a message
aws sqs send-message --queue-url <queue-url> --message-body "Hello"

# Receive messages
aws sqs receive-message --queue-url <queue-url> --max-number-of-messages 10
```

---

## 🔑 Secrets Manager

```bash
# List secrets (just names, not values)
aws secretsmanager list-secrets --query "SecretList[*].Name" --output table

# Get a secret value
aws secretsmanager get-secret-value --secret-id <secret-name> \
  --query SecretString --output text
```

---

## 🐳 ECS

```bash
# List clusters
aws ecs list-clusters

# List running services
aws ecs list-services --cluster <my-cluster>

# Force redeploy a service (picks up new Docker image)
aws ecs update-service --cluster <my-cluster> --service <my-service> --force-new-deployment
```

---

## 🌍 Route 53

```bash
# List hosted zones
aws route53 list-hosted-zones --query "HostedZones[*].[Name,Id]" --output table

# List all DNS records in a zone
aws route53 list-resource-record-sets --hosted-zone-id <zone-id> --output table
```

---

## ⚖️ ELB

```bash
# List load balancers
aws elbv2 describe-load-balancers \
  --query "LoadBalancers[*].[LoadBalancerName,DNSName,State.Code]" --output table

# Check target health
aws elbv2 describe-target-health --target-group-arn <tg-arn>
```

---

## 🚚 CloudFront

```bash
# List distributions
aws cloudfront list-distributions \
  --query "DistributionList.Items[*].[Id,DomainName,Status]" --output table

# Clear entire cache
aws cloudfront create-invalidation --distribution-id <dist-id> --paths "/*"
```

---

## 🛠️ SSM

```bash
# Connect to EC2 without SSH (no key pair needed!)
aws ssm start-session --target <instance-id>

# Run a command on multiple servers at once
aws ssm send-command --targets Key=tag:Environment,Values=prod \
  --document-name AWS-RunShellScript --parameters commands="df -h"

# Get a config value from Parameter Store
aws ssm get-parameter --name /myapp/db-host --query Parameter.Value --output text
```

---

## 🚢 EKS

```bash
# Configure kubectl for your cluster
aws eks update-kubeconfig --region us-east-1 --name <my-cluster>

# Check cluster nodes
kubectl get nodes

# Check pods
kubectl get pods --all-namespaces
```

---

## 🏗️ CloudFormation

```bash
# List all stacks
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE

# Deploy a stack
aws cloudformation create-stack --stack-name <my-stack> \
  --template-body file://template.yaml --capabilities CAPABILITY_IAM

# View stack events (useful for debugging failures)
aws cloudformation describe-stack-events --stack-name <my-stack>
```

---

## 💡 Universal Tricks

```bash
# Make any command output readable as a table
aws <command> --output table

# Filter output to only show what you need
aws <command> --query "field[*].[subfield1,subfield2]"

# Use --dry-run to test EC2 commands without running them
aws ec2 run-instances --dry-run ...

# Get your AWS Account ID
aws sts get-caller-identity --query Account --output text

# Get your current region
aws configure get region
```
