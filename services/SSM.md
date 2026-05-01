# 🛠️ SSM — Systems Manager

> Manage EC2 instances, run commands remotely, store configuration, and patch fleets.

---

## 📋 Table of Contents
- [Session Manager (SSH Alternative)](#session-manager-ssh-alternative)
- [Run Command (Remote Execution)](#run-command-remote-execution)
- [Parameter Store](#parameter-store)
- [Patch Manager](#patch-manager)
- [Inventory](#inventory)

---

## Session Manager (SSH Alternative)

```bash
# Start an interactive session on an EC2 instance — NO SSH KEY NEEDED!
# The instance needs the SSM Agent installed (pre-installed on Amazon Linux 2)
aws ssm start-session \
  --target <instance-id>

# Start a session in a specific shell
aws ssm start-session \
  --target <instance-id> \
  --document-name AWS-StartInteractiveCommand \
  --parameters command="bash"

# Forward a remote port to your local machine (SSH tunnel alternative)
# e.g., access a private RDS database on local port 5432
aws ssm start-session \
  --target <instance-id> \
  --document-name AWS-StartPortForwardingSession \
  --parameters portNumber=5432,localPortNumber=5432
```

---

## Run Command (Remote Execution)

```bash
# Run a shell command on one or multiple EC2 instances simultaneously
# No SSH needed — works on private instances too
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunShellScript \
  --parameters commands="sudo yum update -y && echo Done"

# Run a command on ALL instances with a specific tag
# e.g., update all servers tagged with Environment=Production
aws ssm send-command \
  --targets Key=tag:Environment,Values=Production \
  --document-name AWS-RunShellScript \
  --parameters commands="sudo yum update -y"

# Check the output/result of a run command
aws ssm get-command-invocation \
  --command-id <command-id> \
  --instance-id <instance-id>

# List recently executed commands
aws ssm list-commands

# Run a PowerShell command on Windows instances
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunPowerShellScript \
  --parameters commands="Get-Service"
```

---

## Parameter Store

```bash
# Store a plain text configuration value (e.g., environment name)
aws ssm put-parameter \
  --name /myapp/environment \
  --value "production" \
  --type String

# Store a sensitive value (encrypted with AWS KMS automatically)
# Use SecureString for passwords, API keys, secrets
aws ssm put-parameter \
  --name /myapp/db-password \
  --value "MySecretP@ssword" \
  --type SecureString

# Retrieve a parameter value
aws ssm get-parameter \
  --name /myapp/environment \
  --query "Parameter.Value" \
  --output text

# Retrieve and DECRYPT a SecureString parameter
aws ssm get-parameter \
  --name /myapp/db-password \
  --with-decryption \
  --query "Parameter.Value" \
  --output text

# Get all parameters under a path (hierarchical lookup)
aws ssm get-parameters-by-path \
  --path /myapp/ \
  --recursive \
  --with-decryption

# List all parameters (just names and types)
aws ssm describe-parameters

# Update an existing parameter value
aws ssm put-parameter \
  --name /myapp/db-password \
  --value "NewP@ssword!" \
  --type SecureString \
  --overwrite

# Delete a parameter
aws ssm delete-parameter --name /myapp/db-password
```

---

## Patch Manager

```bash
# Create a patch baseline (which patches to install automatically)
aws ssm create-patch-baseline \
  --name MyPatchBaseline \
  --operating-system AMAZON_LINUX_2 \
  --approval-rules PatchRules='[{"PatchFilterGroup":{"PatchFilters":[{"Key":"SEVERITY","Values":["Critical","Important"]}]},"ApproveAfterDays":7}]'

# Run patching on an instance right now
aws ssm send-command \
  --instance-ids <instance-id> \
  --document-name AWS-RunPatchBaseline \
  --parameters Operation=Install

# Check patch compliance status for an instance
aws ssm describe-instance-patch-states \
  --instance-ids <instance-id>
```

---

## Inventory

```bash
# Start collecting inventory from an instance (software, network, OS info)
aws ssm start-associations-once \
  --association-ids <association-id>

# Get inventory data from an instance (what's installed, running, etc.)
aws ssm get-inventory

# List managed instances and their SSM agent status
aws ssm describe-instance-information
```
