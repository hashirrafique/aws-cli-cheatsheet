# ☁️ AWS CLI Cheatsheet — Copy & Paste Ready Commands

> A **complete reference** for creating and managing **30+ AWS services** using the AWS CLI.  
> Just **copy → paste → run** in your terminal! Every command has a `# comment` explaining exactly what it does.

---

## 🚀 Start Here

| Guide | What's Inside |
|-------|--------------|
| 📖 [SETUP.md](SETUP.md) | Install AWS CLI, configure credentials, fix errors, security tips |
| ⚡ [QUICK_REFERENCE.md](QUICK_REFERENCE.md) | One command per service — the fastest way to get started |

---

## 📁 Services Index (30 Services)

### 🖥️ Compute
| Service | Description | File |
|---------|-------------|------|
| 🖥️ EC2 | Virtual Servers — launch, stop, SSH, key pairs, security groups | [EC2.md](services/EC2.md) |
| ⚡ Lambda | Serverless Functions — create, invoke, triggers, env vars, layers | [Lambda.md](services/Lambda.md) |
| 🐳 ECS | Docker Containers — clusters, services, ECR image registry | [ECS.md](services/ECS.md) |
| 🚢 EKS | Kubernetes — clusters, node groups, kubectl setup, Fargate | [EKS.md](services/EKS.md) |
| ⚙️ Auto Scaling | Scale EC2 automatically based on CPU/schedule | [AutoScaling.md](services/AutoScaling.md) |
| 🌱 Elastic Beanstalk | Deploy apps without managing servers | [ElasticBeanstalk.md](services/ElasticBeanstalk.md) |

### 💾 Storage & Database
| Service | Description | File |
|---------|-------------|------|
| 🪣 S3 | Object Storage — buckets, upload/download, static hosting, versioning | [S3.md](services/S3.md) |
| 🗄️ RDS | Relational Databases — MySQL, PostgreSQL, backups, snapshots | [RDS.md](services/RDS.md) |
| 🗃️ DynamoDB | NoSQL Database — tables, CRUD, queries, indexes, backups | [DynamoDB.md](services/DynamoDB.md) |
| 🔴 ElastiCache | Redis / Memcached — caching clusters, replication groups | [ElastiCache.md](services/ElastiCache.md) |
| 🏦 Redshift | Cloud Data Warehouse — clusters, SQL queries, serverless | [Redshift.md](services/Redshift.md) |

### 🌐 Networking & Delivery
| Service | Description | File |
|---------|-------------|------|
| 🌐 VPC | Virtual Private Cloud — subnets, IGW, route tables, NAT | [VPC.md](services/VPC.md) |
| ⚖️ ELB | Load Balancers — ALB, NLB, target groups, routing rules | [ELB.md](services/ELB.md) |
| 🌍 Route 53 | DNS — hosted zones, A/CNAME/Alias records, health checks | [Route53.md](services/Route53.md) |
| 🚚 CloudFront | CDN — global content delivery, cache invalidation | [CloudFront.md](services/CloudFront.md) |
| 🌉 API Gateway | REST & HTTP APIs — routes, Lambda integration, custom domains | [APIGateway.md](services/APIGateway.md) |

### 🔒 Security & Identity
| Service | Description | File |
|---------|-------------|------|
| 🔐 IAM | Users, roles, groups, policies, access keys | [IAM.md](services/IAM.md) |
| 👤 Cognito | User authentication — sign-up, sign-in, JWT tokens | [Cognito.md](services/Cognito.md) |
| 🔑 Secrets Manager | Store & auto-rotate passwords, API keys, DB credentials | [SecretsManager.md](services/SecretsManager.md) |
| 🔒 ACM | Free SSL/TLS certificates — request, validate, attach to ALB | [ACM.md](services/ACM.md) |
| 🛡️ WAF | Web Application Firewall — block SQL injection, XSS, bots | [WAF.md](services/WAF.md) |

### 📊 Monitoring & Management
| Service | Description | File |
|---------|-------------|------|
| 📊 CloudWatch | Metrics, logs, alarms, dashboards | [CloudWatch.md](services/CloudWatch.md) |
| 🏗️ CloudFormation | Infrastructure as Code — stacks, change sets, drift detection | [CloudFormation.md](services/CloudFormation.md) |
| 🛠️ SSM | Remote commands, SSH-free sessions, Parameter Store | [SSM.md](services/SSM.md) |

### 📨 Messaging & Events
| Service | Description | File |
|---------|-------------|------|
| 🔔 SNS | Pub/sub notifications — email, SMS, Lambda triggers | [SNS.md](services/SNS.md) |
| 📨 SQS | Message queues — standard, FIFO, dead letter queues | [SQS.md](services/SQS.md) |
| 📡 Kinesis | Real-time data streaming — Firehose → S3 delivery | [Kinesis.md](services/Kinesis.md) |
| 📧 SES | Send emails — templates, bounce handling, SMTP | [SES.md](services/SES.md) |
| 🔁 Step Functions | Serverless workflow orchestration — state machines | [StepFunctions.md](services/StepFunctions.md) |

### 📈 Analytics & CI/CD
| Service | Description | File |
|---------|-------------|------|
| 🔍 Athena | SQL queries directly on S3 data — no server needed | [Athena.md](services/Athena.md) |
| 🔄 CI/CD | CodeBuild + CodeDeploy + CodePipeline — full pipeline | [CICD.md](services/CICD.md) |

---

## 💡 How to Use This Repo

### Step 1 — Find your service
Click the file link in the table above.

### Step 2 — Copy a command
Each command block has `#` comments above every line explaining what it does.

### Step 3 — Replace the placeholders
Replace anything in `<angle brackets>` with your real values:
```bash
# Example — BEFORE:
aws s3 cp <local-file.txt> s3://<my-bucket-name>/

# Example — AFTER:
aws s3 cp report.txt s3://my-company-data/
```

### Step 4 — Paste and run!

---

## 🔤 Common Placeholders Explained

| Placeholder | What to Replace With | Example |
|-------------|---------------------|---------|
| `<region>` | AWS region code | `us-east-1` |
| `<account-id>` | Your 12-digit AWS account ID | `123456789012` |
| `<instance-id>` | EC2 instance ID | `i-0abc123def456` |
| `<sg-id>` | Security group ID | `sg-0abc123def456` |
| `<subnet-id>` | Subnet ID | `subnet-0abc123` |
| `<vpc-id>` | VPC ID | `vpc-0abc123` |
| `<my-bucket-name>` | S3 bucket name (globally unique) | `hashir-my-app-data` |
| `<my-key-pair>` | EC2 key pair name | `my-laptop-key` |

---

## ⚠️ Platform Notes

Some commands differ between **macOS** and **Linux**:

```bash
# Get timestamp from 1 hour ago:
# macOS:
date -v-1H +%s000
# Linux:
date -d '1 hour ago' +%s000

# AWS CLI Lambda --payload (v2 requires base64 on some platforms):
# Add this flag if you get "Invalid base64" errors:
aws lambda invoke --cli-binary-format raw-in-base64-out \
  --payload '{"key":"value"}' ...
```

---

## 🤝 Contributing

Found an error or want to add a service? Open a Pull Request!

1. Fork this repo
2. Add your service file in `services/YourService.md`
3. Follow the same comment style
4. Update `README.md` with the new entry
5. Submit a PR!

---

⭐ **Star this repo** if it saves you time!
