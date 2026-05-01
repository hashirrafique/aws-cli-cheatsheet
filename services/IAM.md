# 🔐 IAM — Identity & Access Management

> Create users, roles, groups, and manage access permissions.

---

## 📋 Table of Contents
- [Users](#users)
- [Groups](#groups)
- [Roles](#roles)
- [Policies](#policies)
- [Access Keys](#access-keys)

---

## Users

```bash
# Create a new IAM user (no permissions by default)
aws iam create-user --user-name <username>

# List all IAM users in your AWS account
aws iam list-users

# Get details about a specific user
aws iam get-user --user-name <username>

# Add a user to a group (user inherits the group's permissions)
aws iam add-user-to-group \
  --user-name <username> \
  --group-name <group-name>

# Permanently delete a user (must remove access keys, policies first)
aws iam delete-user --user-name <username>

# Enable AWS Console login for the user with a temporary password
# --password-reset-required: forces them to change password on first login
aws iam create-login-profile \
  --user-name <username> \
  --password <TempPassword123!> \
  --password-reset-required
```

---

## Groups

```bash
# Create a group — groups make it easy to apply the same permissions to multiple users
aws iam create-group --group-name <group-name>

# List all IAM groups
aws iam list-groups

# Attach a pre-built AWS managed policy to the group
# AdministratorAccess: full access to ALL AWS services (use with caution!)
aws iam attach-group-policy \
  --group-name <group-name> \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# See which users are in a group
aws iam get-group --group-name <group-name>

# Delete a group (remove all users and policies from it first)
aws iam delete-group --group-name <group-name>
```

---

## Roles

```bash
# Create a role that EC2 instances can assume
# The trust policy defines WHO can use this role (here: EC2 service)
aws iam create-role \
  --role-name <ec2-role> \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "ec2.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Give the role permission to READ from S3
# AmazonS3ReadOnlyAccess is a pre-built AWS managed policy
aws iam attach-role-policy \
  --role-name <ec2-role> \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create an instance profile container (required to attach roles to EC2)
aws iam create-instance-profile --instance-profile-name <my-profile>

# Put the role INSIDE the instance profile
aws iam add-role-to-instance-profile \
  --instance-profile-name <my-profile> \
  --role-name <ec2-role>

# List all IAM roles
aws iam list-roles

# Delete a role (detach all policies first)
aws iam delete-role --role-name <ec2-role>
```

---

## Policies

```bash
# Create a custom permission policy from a JSON file you write
aws iam create-policy \
  --policy-name <my-custom-policy> \
  --policy-document file://policy.json

# List only the custom policies YOU created (not AWS managed ones)
aws iam list-policies --scope Local

# Attach your custom policy directly to a specific user
aws iam attach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::<account-id>:policy/<my-custom-policy>

# Remove a policy from a user
aws iam detach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::<account-id>:policy/<my-custom-policy>

# ── Commonly Used AWS Managed Policy ARNs ──────────────────────────────
# Full admin access:       arn:aws:iam::aws:policy/AdministratorAccess
# Read-only everything:   arn:aws:iam::aws:policy/ReadOnlyAccess
# S3 full control:        arn:aws:iam::aws:policy/AmazonS3FullAccess
# EC2 full control:       arn:aws:iam::aws:policy/AmazonEC2FullAccess
# Lambda full control:    arn:aws:iam::aws:policy/AWSLambdaFullAccess
```

---

## Access Keys

```bash
# Create CLI/SDK access keys for a user
# SAVE the SecretAccessKey — it is shown ONLY ONCE!
aws iam create-access-key --user-name <username>

# List existing access keys for a user (shows IDs but NOT secret keys)
aws iam list-access-keys --user-name <username>

# Temporarily disable a key without deleting it (useful during rotation)
aws iam update-access-key \
  --user-name <username> \
  --access-key-id <AKIA...> \
  --status Inactive

# Permanently delete an access key
aws iam delete-access-key \
  --user-name <username> \
  --access-key-id <AKIA...>
```
