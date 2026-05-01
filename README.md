# ☁️ AWS CLI Cheatsheet — Copy & Paste Ready Commands

> A complete reference for creating and managing AWS services using the AWS CLI.  
> Just **copy → paste → run** in your terminal!

---

## 🚀 Prerequisites

```bash
# Install AWS CLI (macOS)
brew install awscli

# Configure your credentials
aws configure
# Enter: AWS Access Key ID, Secret Access Key, Region, Output format
```

---

## 📁 Services Index

| Service | Description | File |
|---------|-------------|------|
| 🖥️ EC2 | Virtual Servers | [EC2.md](services/EC2.md) |
| 🪣 S3 | Object Storage | [S3.md](services/S3.md) |
| 🗄️ RDS | Relational Databases | [RDS.md](services/RDS.md) |
| ⚡ Lambda | Serverless Functions | [Lambda.md](services/Lambda.md) |
| 🌐 VPC | Virtual Private Cloud | [VPC.md](services/VPC.md) |
| 🔐 IAM | Identity & Access Management | [IAM.md](services/IAM.md) |
| 📊 CloudWatch | Monitoring & Logs | [CloudWatch.md](services/CloudWatch.md) |
| 🔔 SNS | Simple Notification Service | [SNS.md](services/SNS.md) |
| 📨 SQS | Simple Queue Service | [SQS.md](services/SQS.md) |
| 🔑 Secrets Manager | Store Secrets | [SecretsManager.md](services/SecretsManager.md) |
| 🌍 Route 53 | DNS Management | [Route53.md](services/Route53.md) |
| ⚖️ ELB | Load Balancers | [ELB.md](services/ELB.md) |
| 🐳 ECS | Container Service | [ECS.md](services/ECS.md) |
| 🗃️ DynamoDB | NoSQL Database | [DynamoDB.md](services/DynamoDB.md) |
| 🚚 CloudFront | CDN | [CloudFront.md](services/CloudFront.md) |

---

## 💡 Tips

- Replace values in `< >` with your actual values before running.
- Use `--dry-run` flag on EC2 commands to test without executing.
- Add `--output table` for human-readable output.
- Add `--region us-east-1` to target a specific region.

---

## 🤝 Contributing

Feel free to open a PR to add more services or commands!

---

⭐ **Star this repo** if it saves you time!
