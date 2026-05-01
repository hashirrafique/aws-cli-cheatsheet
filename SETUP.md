# 🛠️ AWS CLI Setup Guide

> Complete guide to install, configure, and get the most out of the AWS CLI.

---

## 📥 Installation

### macOS
```bash
# Option 1: Using Homebrew (recommended)
brew install awscli

# Option 2: Official installer
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /

# Verify installation
aws --version
# Expected output: aws-cli/2.x.x Python/3.x.x ...
```

### Linux (Ubuntu/Debian)
```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version
```

### Windows
```powershell
# Download the installer from:
# https://awscli.amazonaws.com/AWSCLIV2.msi
# Run it, then verify:
aws --version
```

---

## 🔑 Getting Your AWS Credentials

1. Log in to the [AWS Console](https://console.aws.amazon.com)
2. Click your name (top-right) → **Security credentials**
3. Scroll to **Access keys** → Click **Create access key**
4. Choose **CLI** as the use case
5. Download the `.csv` file — **the secret key is shown only ONCE**

---

## ⚙️ Configuration

### Basic Setup (Single Account)
```bash
# Run this and fill in the prompts:
aws configure

# You'll be asked for:
# AWS Access Key ID:     AKIAIOSFODNN7EXAMPLE
# AWS Secret Access Key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
# Default region name:  us-east-1
# Default output format: table   ← (table is most readable; options: json, text, table)
```

### Multiple Accounts / Profiles
```bash
# Set up a profile named "work" for a different AWS account
aws configure --profile work

# Set up a profile named "personal"
aws configure --profile personal

# Use a specific profile for a single command
aws s3 ls --profile work

# Set a profile for the entire terminal session
export AWS_PROFILE=work

# List all configured profiles
cat ~/.aws/credentials
```

### Config File Locations
```bash
# Credentials (Access Key + Secret Key)
~/.aws/credentials

# Configuration (region, output format)
~/.aws/config

# View current configuration
aws configure list

# View all profiles
aws configure list-profiles
```

---

## 🌍 Regions

```bash
# List all available AWS regions
aws ec2 describe-regions --query "Regions[*].RegionName" --output table

# Common region codes:
# us-east-1       = US East (N. Virginia)  ← Default, cheapest for many services
# us-west-2       = US West (Oregon)
# eu-west-1       = Europe (Ireland)
# ap-south-1      = Asia Pacific (Mumbai)
# ap-southeast-1  = Asia Pacific (Singapore)

# Set default region
aws configure set region us-east-1

# Override region for a single command
aws s3 ls --region eu-west-1
```

---

## 🎨 Output Formats

```bash
# JSON (default) — full data, good for scripting
aws ec2 describe-instances --output json

# Table — easy to read in terminal ✅ recommended for humans
aws ec2 describe-instances --output table

# Text — space-separated, good for piping to grep/awk
aws ec2 describe-instances --output text

# YAML — human-readable, like JSON but cleaner (AWS CLI v2 only)
aws ec2 describe-instances --output yaml
```

---

## 🔍 Filtering Output with --query

```bash
# The --query flag uses JMESPath syntax to filter JSON output

# Get only instance IDs
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].InstanceId" \
  --output text

# Get multiple fields as a table
aws ec2 describe-instances \
  --query "Reservations[*].Instances[*].[InstanceId,InstanceType,State.Name]" \
  --output table

# Filter + format in one step
aws s3api list-buckets \
  --query "Buckets[*].[Name,CreationDate]" \
  --output table
```

---

## 🚨 Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Unable to locate credentials` | AWS CLI not configured | Run `aws configure` |
| `An error occurred (AuthFailure)` | Wrong or expired credentials | Re-run `aws configure` with fresh keys |
| `An error occurred (AccessDenied)` | Your IAM user lacks permissions | Attach the needed IAM policy to your user |
| `Could not connect to the endpoint URL` | Wrong region | Add `--region us-east-1` or fix in `aws configure` |
| `command not found: aws` | AWS CLI not installed | Install it using the instructions above |
| `Parameter validation failed` | Wrong value format | Check the `< >` placeholders — replace them with real values |

---

## 🔐 Security Best Practices

```bash
# ✅ DO: Use IAM roles for EC2/Lambda (no keys needed)
# ✅ DO: Use AWS profiles instead of setting env vars in scripts
# ✅ DO: Rotate access keys regularly (every 90 days)
# ✅ DO: Use least-privilege IAM policies (only grant what's needed)
# ✅ DO: Store secrets in Secrets Manager, not in code or .env files
# ✅ DO: Enable MFA on your AWS root account

# ❌ DON'T: Hardcode credentials in your code
# ❌ DON'T: Commit .env files with AWS keys to Git
# ❌ DON'T: Use the root account for daily work — create an IAM admin user
# ❌ DON'T: Give AdministratorAccess to every IAM user

# Check for exposed credentials in your git history
git log -p | grep -i "AKIA"

# Use environment variables for CI/CD (GitHub Actions, etc.)
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
export AWS_DEFAULT_REGION=us-east-1
```

---

## 🔧 Useful CLI Tricks

```bash
# Auto-complete commands (add to ~/.zshrc or ~/.bashrc)
complete -C '/usr/local/bin/aws_completer' aws

# Get help for any command
aws ec2 --help
aws s3 cp --help
aws lambda create-function --help

# Use --debug to see full HTTP requests (useful for troubleshooting)
aws s3 ls --debug

# Pipe output through jq for complex JSON parsing (brew install jq)
aws ec2 describe-instances | jq '.Reservations[].Instances[].PublicIpAddress'

# Use --no-cli-pager to prevent output from opening in a pager
aws ec2 describe-instances --no-cli-pager

# Dry run EC2 commands (test without actually doing anything)
aws ec2 run-instances --dry-run ...
```

---

## 📱 AWS CLI vs Console vs SDK

| Tool | Best For |
|------|----------|
| **AWS Console** (browser) | Learning, visual management, one-off tasks |
| **AWS CLI** (this repo!) | Scripting, automation, copy-paste operations |
| **AWS SDK** (Python/Node/etc.) | Application code that calls AWS APIs |
| **CloudFormation/Terraform** | Repeatable infrastructure setup |
