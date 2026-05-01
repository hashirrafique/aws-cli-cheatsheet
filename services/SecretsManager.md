# 🔑 Secrets Manager — Store & Retrieve Secrets

> Securely store and automatically rotate API keys, passwords, database credentials, and tokens. Never hardcode secrets in your code!

---

## 📋 Table of Contents
- [Create & Store Secrets](#create--store-secrets)
- [Retrieve Secrets](#retrieve-secrets)
- [Update & Rotate](#update--rotate)
- [Delete & Restore](#delete--restore)

---

## 💡 When to Use What
| Service | Best For |
|---------|----------|
| **Secrets Manager** | Passwords, API keys, DB credentials, with auto-rotation |
| **SSM Parameter Store** | Config values, feature flags, non-sensitive settings (free tier) |

---

## Create & Store Secrets

```bash
# Store a simple plain text secret (e.g., an API key)
# --name: the path/name for this secret (use / to organize like folders)
# --description: human-readable note about what this secret is
# --secret-string: the actual secret value
aws secretsmanager create-secret \
  --name /myapp/api-key \
  --description "Third-party API key for payment service" \
  --secret-string "super-secret-api-key-12345"

# Store a JSON object secret (recommended for DB credentials)
# This lets your app read individual fields like username, password, host separately
aws secretsmanager create-secret \
  --name /myapp/db-credentials \
  --description "Production database credentials" \
  --secret-string '{
    "username": "admin",
    "password": "MyP@ssw0rd!",
    "host": "db.example.com",
    "port": 5432,
    "dbname": "production"
  }'

# Store a secret from a file (e.g., SSL certificates, private keys)
aws secretsmanager create-secret \
  --name /myapp/ssl-cert \
  --description "SSL private key" \
  --secret-string file://certificate.pem

# List all secrets in your account (shows names and metadata, NOT values)
aws secretsmanager list-secrets

# Describe a secret (get metadata, ARN, rotation config — not the actual value)
aws secretsmanager describe-secret \
  --secret-id /myapp/api-key
```

---

## Retrieve Secrets

```bash
# Get the value of a secret (plain text)
# --query SecretString: extract just the value, not the full JSON response
aws secretsmanager get-secret-value \
  --secret-id /myapp/api-key \
  --query SecretString \
  --output text

# Get a JSON secret and extract a specific field using jq
# Install jq: brew install jq
aws secretsmanager get-secret-value \
  --secret-id /myapp/db-credentials \
  --query SecretString \
  --output text | jq -r '.password'

# Get the database host from the secret
aws secretsmanager get-secret-value \
  --secret-id /myapp/db-credentials \
  --query SecretString \
  --output text | jq -r '.host'

# Get a specific version of a secret (for rollback purposes)
# --version-stage AWSPREVIOUS: the previous version (before last rotation)
aws secretsmanager get-secret-value \
  --secret-id /myapp/api-key \
  --version-stage AWSPREVIOUS

# In your app code, use the AWS SDK instead of CLI — never print secrets to terminal!
# Python example:
# import boto3, json
# client = boto3.client('secretsmanager')
# secret = json.loads(client.get_secret_value(SecretId='/myapp/db-credentials')['SecretString'])
# password = secret['password']
```

---

## Update & Rotate

```bash
# Update/overwrite a secret with a new value
# --secret-string: the new secret value
aws secretsmanager put-secret-value \
  --secret-id /myapp/api-key \
  --secret-string "new-api-key-67890"

# Update a JSON secret (replace all fields)
aws secretsmanager put-secret-value \
  --secret-id /myapp/db-credentials \
  --secret-string '{
    "username": "admin",
    "password": "NewP@ssw0rd!",
    "host": "db.example.com",
    "port": 5432
  }'

# Enable automatic rotation using a Lambda function
# AWS provides pre-built rotation Lambdas for RDS, Redshift, DocumentDB
# --rotation-rules: rotate every 30 days automatically
aws secretsmanager rotate-secret \
  --secret-id /myapp/db-credentials \
  --rotation-lambda-arn arn:aws:lambda:<region>:<account-id>:function:SecretsRotator \
  --rotation-rules AutomaticallyAfterDays=30

# Trigger a rotation immediately (without waiting for the schedule)
aws secretsmanager rotate-secret \
  --secret-id /myapp/db-credentials
```

---

## Delete & Restore

```bash
# Delete a secret with a 7-day recovery window (can be restored within 7 days)
# This is the safe way — you have time to recover if deleted by mistake
aws secretsmanager delete-secret \
  --secret-id /myapp/api-key

# Delete with a custom recovery window (min 7 days, max 30 days)
aws secretsmanager delete-secret \
  --secret-id /myapp/api-key \
  --recovery-window-in-days 14

# PERMANENTLY delete a secret — NO recovery possible!
# Use only when you are absolutely sure you don't need it
aws secretsmanager delete-secret \
  --secret-id /myapp/api-key \
  --force-delete-without-recovery

# Restore a deleted secret (must be within the recovery window)
aws secretsmanager restore-secret \
  --secret-id /myapp/api-key
```
