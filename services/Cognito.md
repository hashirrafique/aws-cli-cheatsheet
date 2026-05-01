# 👤 Cognito — User Authentication & Authorization

> Add user sign-up, sign-in, and access control to your apps.

---

## 📋 Table of Contents
- [User Pools](#user-pools)
- [App Clients](#app-clients)
- [Users Management](#users-management)
- [Identity Pools (Federated)](#identity-pools-federated)

---

## User Pools

```bash
# Create a User Pool — a user directory for your application
# --policies: enforce strong password rules
aws cognito-idp create-user-pool \
  --pool-name <my-user-pool> \
  --policies PasswordPolicy='{MinimumLength=8,RequireUppercase=true,RequireLowercase=true,RequireNumbers=true}' \
  --auto-verified-attributes email \
  --username-attributes email

# List all User Pools in your account
aws cognito-idp list-user-pools --max-results 20

# Describe a User Pool (settings, ARN, ID, etc.)
aws cognito-idp describe-user-pool \
  --user-pool-id <user-pool-id>

# Delete a User Pool (permanently deletes all users inside!)
aws cognito-idp delete-user-pool \
  --user-pool-id <user-pool-id>
```

---

## App Clients

```bash
# Create an App Client — your web/mobile app uses this to call Cognito APIs
# --no-generate-secret: for public clients (web/mobile apps without a backend)
aws cognito-idp create-user-pool-client \
  --user-pool-id <user-pool-id> \
  --client-name <my-web-app> \
  --no-generate-secret \
  --explicit-auth-flows ALLOW_USER_PASSWORD_AUTH ALLOW_REFRESH_TOKEN_AUTH

# List all app clients for a user pool
aws cognito-idp list-user-pool-clients \
  --user-pool-id <user-pool-id>

# Get details of a specific app client
aws cognito-idp describe-user-pool-client \
  --user-pool-id <user-pool-id> \
  --client-id <client-id>
```

---

## Users Management

```bash
# Create a new user in the pool (admin action — bypasses sign-up flow)
# --temporary-password: user must change it on first login
aws cognito-idp admin-create-user \
  --user-pool-id <user-pool-id> \
  --username john@example.com \
  --temporary-password TempPass123! \
  --user-attributes Name=email,Value=john@example.com Name=email_verified,Value=true

# List all users in the pool
aws cognito-idp list-users \
  --user-pool-id <user-pool-id>

# Search users by attribute (e.g., find by email)
aws cognito-idp list-users \
  --user-pool-id <user-pool-id> \
  --filter "email = \"john@example.com\""

# Disable a user (they can no longer sign in)
aws cognito-idp admin-disable-user \
  --user-pool-id <user-pool-id> \
  --username john@example.com

# Enable a previously disabled user
aws cognito-idp admin-enable-user \
  --user-pool-id <user-pool-id> \
  --username john@example.com

# Force reset a user's password (they'll get a verification code)
aws cognito-idp admin-reset-user-password \
  --user-pool-id <user-pool-id> \
  --username john@example.com

# Permanently delete a user from the pool
aws cognito-idp admin-delete-user \
  --user-pool-id <user-pool-id> \
  --username john@example.com

# Sign in as a user and get JWT tokens (for testing)
aws cognito-idp admin-initiate-auth \
  --user-pool-id <user-pool-id> \
  --client-id <client-id> \
  --auth-flow ADMIN_NO_SRP_AUTH \
  --auth-parameters USERNAME=john@example.com,PASSWORD=Password123!
```

---

## Identity Pools (Federated)

```bash
# Create an Identity Pool — grants AWS credentials to authenticated users
# Allows users to directly call AWS services (e.g., upload to S3)
aws cognito-identity create-identity-pool \
  --identity-pool-name <my-identity-pool> \
  --allow-unauthenticated-identities \
  --cognito-identity-providers ProviderName=cognito-idp.<region>.amazonaws.com/<user-pool-id>,ClientId=<client-id>

# List all identity pools
aws cognito-identity list-identity-pools --max-results 20

# Delete an identity pool
aws cognito-identity delete-identity-pool \
  --identity-pool-id <identity-pool-id>
```
