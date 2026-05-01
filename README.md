# ☁️ AWS CLI Cheatsheet — Copy & Paste Ready Commands

> A **complete reference** for creating and managing AWS services using the AWS CLI.  
> Just **copy → paste → run** in your terminal! Every command has a comment explaining what it does.

---

## 🚀 Prerequisites

```bash
# Install AWS CLI on macOS using Homebrew
brew install awscli

# Install AWS CLI on Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install

# Verify installation
aws --version

# Configure your credentials (runs interactively)
# Enter: AWS Access Key ID, Secret Access Key, Default Region, Output format
aws configure

# Set output to table format globally (easier to read)
aws configure set output table
```

---

## 📁 Services Index (30 Services)

### 🖥️ Compute
| Service | Description | File |
|---------|-------------|------|
| 🖥️ EC2 | Virtual Servers | [EC2.md](services/EC2.md) |
| ⚡ Lambda | Serverless Functions | [Lambda.md](services/Lambda.md) |
| 🐳 ECS | Docker Container Service | [ECS.md](services/ECS.md) |
| 🚢 EKS | Kubernetes Service | [EKS.md](services/EKS.md) |
| ⚙️ Auto Scaling | Auto-scale EC2 capacity | [AutoScaling.md](services/AutoScaling.md) |
| 🌱 Elastic Beanstalk | Easy App Deployment | [ElasticBeanstalk.md](services/ElasticBeanstalk.md) |

### 💾 Storage & Database
| Service | Description | File |
|---------|-------------|------|
| 🪣 S3 | Object Storage | [S3.md](services/S3.md) |
| 🗄️ RDS | Relational Databases (MySQL/Postgres) | [RDS.md](services/RDS.md) |
| 🗃️ DynamoDB | NoSQL Database | [DynamoDB.md](services/DynamoDB.md) |
| 🔴 ElastiCache | Redis / Memcached Caching | [ElastiCache.md](services/ElastiCache.md) |
| 🏦 Redshift | Cloud Data Warehouse | [Redshift.md](services/Redshift.md) |

### 🌐 Networking & Delivery
| Service | Description | File |
|---------|-------------|------|
| 🌐 VPC | Virtual Private Cloud | [VPC.md](services/VPC.md) |
| ⚖️ ELB | Application Load Balancer | [ELB.md](services/ELB.md) |
| 🌍 Route 53 | DNS Management | [Route53.md](services/Route53.md) |
| 🚚 CloudFront | CDN (Content Delivery Network) | [CloudFront.md](services/CloudFront.md) |
| 🌉 API Gateway | REST & HTTP APIs | [APIGateway.md](services/APIGateway.md) |

### 🔒 Security & Identity
| Service | Description | File |
|---------|-------------|------|
| 🔐 IAM | Identity & Access Management | [IAM.md](services/IAM.md) |
| 👤 Cognito | User Authentication | [Cognito.md](services/Cognito.md) |
| 🔑 Secrets Manager | Store & Retrieve Secrets | [SecretsManager.md](services/SecretsManager.md) |
| 🔒 ACM | SSL/TLS Certificates | [ACM.md](services/ACM.md) |
| 🛡️ WAF | Web Application Firewall | [WAF.md](services/WAF.md) |

### 📊 Monitoring & Management
| Service | Description | File |
|---------|-------------|------|
| 📊 CloudWatch | Monitoring, Logs & Alarms | [CloudWatch.md](services/CloudWatch.md) |
| 🏗️ CloudFormation | Infrastructure as Code | [CloudFormation.md](services/CloudFormation.md) |
| 🛠️ SSM | Systems Manager | [SSM.md](services/SSM.md) |

### 📨 Messaging & Events
| Service | Description | File |
|---------|-------------|------|
| 🔔 SNS | Simple Notification Service | [SNS.md](services/SNS.md) |
| 📨 SQS | Simple Queue Service | [SQS.md](services/SQS.md) |
| 📡 Kinesis | Real-Time Data Streaming | [Kinesis.md](services/Kinesis.md) |
| 📧 SES | Simple Email Service | [SES.md](services/SES.md) |
| 🔁 Step Functions | Workflow Orchestration | [StepFunctions.md](services/StepFunctions.md) |

### 📈 Analytics & CI/CD
| Service | Description | File |
|---------|-------------|------|
| 🔍 Athena | SQL Queries on S3 | [Athena.md](services/Athena.md) |
| 🏦 Redshift | Data Warehouse SQL | [Redshift.md](services/Redshift.md) |
| 🔄 CodePipeline/Build/Deploy | Full CI/CD Pipeline | [CICD.md](services/CICD.md) |

---

## 💡 Pro Tips

```bash
# Format output as a table (easy to read)
aws ec2 describe-instances --output table

# Format as JSON (useful for scripts)
aws ec2 describe-instances --output json

# Filter output with JMESPath queries (--query flag)
aws ec2 describe-instances --query "Reservations[*].Instances[*].InstanceId"

# Dry run (test without actually doing it — EC2 commands)
aws ec2 run-instances --dry-run ...

# Set a default region without passing --region every time
export AWS_DEFAULT_REGION=us-east-1

# Use multiple AWS profiles (accounts)
aws configure --profile work
aws s3 ls --profile work

# Get your current AWS identity (who you are logged in as)
aws sts get-caller-identity

# Get your account ID
aws sts get-caller-identity --query Account --output text
```

---

## 📝 How to Read the Commands

- `<value>` — Replace with your actual value (remove the angle brackets)
- `[optional]` — Optional parameter, can be omitted
- Comments starting with `#` explain what the command does

---

## 🤝 Contributing

Found a missing service or want to add more commands? Open a PR!

---

⭐ **Star this repo** if it saves you time!
