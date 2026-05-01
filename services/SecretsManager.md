# 🔑 Secrets Manager — Store & Retrieve Secrets

> Securely store API keys, passwords, database credentials, and other secrets.

---

## 📋 Table of Contents
- [Create & Store Secrets](#create--store-secrets)
- [Retrieve Secrets](#retrieve-secrets)
- [Update & Rotate](#update--rotate)
- [Delete Secrets](#delete-secrets)

---

## Create & Store Secrets

```bash
# Store a plain text secret
aws secretsmanager create-secret \
  --name /myapp/api-key \
  --description "My app API key" \
  --secret-string "super-secret-api-key-12345"

# Store a JSON secret (e.g., DB credentials)
aws secretsmanager create-secret \
  --name /myapp/db-credentials \
  --description "Database credentials" \
  --secret-string '{"username":"admin","password":"MyP@ssw0rd!","host":"db.example.com","port":5432}'

# Store a secret from a file
aws secretsmanager create-secret \
  --name /myapp/ssl-cert \
  --secret-string file://certificate.pem

# List all secrets
aws secretsmanager list-secrets
```

---

## Retrieve Secrets

```bash
# Get a secret value (plain text)
aws secretsmanager get-secret-value \
  --secret-id /myapp/api-key \
  --query SecretString \
  --output text

# Get a JSON secret and parse with jq
aws secretsmanager get-secret-value \
  --secret-id /myapp/db-credentials \
  --query SecretString \
  --output text | jq -r '.password'

# Describe a secret (metadata only, no value)
aws secretsmanager describe-secret \
  --secret-id /myapp/api-key
```

---

## Update & Rotate

```bash
# Update a secret value
aws secretsmanager put-secret-value \
  --secret-id /myapp/api-key \
  --secret-string "new-api-key-67890"

# Update a JSON secret
aws secretsmanager put-secret-value \
  --secret-id /myapp/db-credentials \
  --secret-string '{"username":"admin","password":"NewP@ssw0rd!","host":"db.example.com"}'

# Enable automatic rotation (Lambda-based)
aws secretsmanager rotate-secret \
  --secret-id /myapp/db-credentials \
  --rotation-lambda-arn arn:aws:lambda:<region>:<account-id>:function:SecretsRotator \
  --rotation-rules AutomaticallyAfterDays=30
```

---

## Delete Secrets

```bash
# Delete a secret (with 7-day recovery window)
aws secretsmanager delete-secret \
  --secret-id /myapp/api-key

# Delete immediately (no recovery)
aws secretsmanager delete-secret \
  --secret-id /myapp/api-key \
  --force-delete-without-recovery

# Restore a deleted secret (within recovery window)
aws secretsmanager restore-secret \
  --secret-id /myapp/api-key
```
