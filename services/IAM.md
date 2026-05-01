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
# Create a new IAM user
aws iam create-user --user-name <username>

# List all IAM users
aws iam list-users

# Get user details
aws iam get-user --user-name <username>

# Add user to a group
aws iam add-user-to-group \
  --user-name <username> \
  --group-name <group-name>

# Delete user
aws iam delete-user --user-name <username>

# Enable console login with a password
aws iam create-login-profile \
  --user-name <username> \
  --password <TempPassword123!> \
  --password-reset-required
```

---

## Groups

```bash
# Create a group
aws iam create-group --group-name <group-name>

# List all groups
aws iam list-groups

# Attach a managed policy to a group
aws iam attach-group-policy \
  --group-name <group-name> \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# List users in a group
aws iam get-group --group-name <group-name>

# Delete a group
aws iam delete-group --group-name <group-name>
```

---

## Roles

```bash
# Create an EC2 role (lets EC2 call AWS services)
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

# Attach S3 read access to the role
aws iam attach-role-policy \
  --role-name <ec2-role> \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create an instance profile and attach role (for EC2)
aws iam create-instance-profile --instance-profile-name <my-profile>
aws iam add-role-to-instance-profile \
  --instance-profile-name <my-profile> \
  --role-name <ec2-role>

# List roles
aws iam list-roles

# Delete a role
aws iam delete-role --role-name <ec2-role>
```

---

## Policies

```bash
# Create a custom policy from a JSON file
aws iam create-policy \
  --policy-name <my-custom-policy> \
  --policy-document file://policy.json

# List all managed policies you created
aws iam list-policies --scope Local

# Attach a policy to a user
aws iam attach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::<account-id>:policy/<my-custom-policy>

# Detach a policy from a user
aws iam detach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::<account-id>:policy/<my-custom-policy>

# Common managed policy ARNs:
# AdministratorAccess:     arn:aws:iam::aws:policy/AdministratorAccess
# ReadOnlyAccess:          arn:aws:iam::aws:policy/ReadOnlyAccess
# AmazonS3FullAccess:      arn:aws:iam::aws:policy/AmazonS3FullAccess
# AmazonEC2FullAccess:     arn:aws:iam::aws:policy/AmazonEC2FullAccess
# AWSLambdaFullAccess:     arn:aws:iam::aws:policy/AWSLambdaFullAccess
```

---

## Access Keys

```bash
# Create access keys for a user (for CLI/SDK use)
aws iam create-access-key --user-name <username>

# List access keys for a user
aws iam list-access-keys --user-name <username>

# Deactivate an access key
aws iam update-access-key \
  --user-name <username> \
  --access-key-id <AKIA...> \
  --status Inactive

# Delete an access key
aws iam delete-access-key \
  --user-name <username> \
  --access-key-id <AKIA...>
```
