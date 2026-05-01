# 🗄️ RDS — Relational Database Service

> Create and manage MySQL, PostgreSQL, and other relational databases on AWS.

---

## 📋 Table of Contents
- [Subnet Groups](#subnet-groups)
- [Create Database](#create-database)
- [Describe & Connect](#describe--connect)
- [Snapshots & Backups](#snapshots--backups)
- [Modify & Delete](#modify--delete)

---

## Subnet Groups

```bash
# Create a DB subnet group (required before creating RDS)
aws rds create-db-subnet-group \
  --db-subnet-group-name <my-subnet-group> \
  --db-subnet-group-description "My DB Subnet Group" \
  --subnet-ids <subnet-id-1> <subnet-id-2>

# List subnet groups
aws rds describe-db-subnet-groups
```

---

## Create Database

```bash
# Create a MySQL RDS instance (Free Tier eligible)
aws rds create-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --db-instance-class db.t3.micro \
  --engine mysql \
  --engine-version 8.0 \
  --master-username admin \
  --master-user-password <YourPassword123!> \
  --allocated-storage 20 \
  --no-multi-az \
  --publicly-accessible \
  --db-subnet-group-name <my-subnet-group> \
  --vpc-security-group-ids <sg-id>

# Create a PostgreSQL RDS instance
aws rds create-db-instance \
  --db-instance-identifier <my-postgres-db> \
  --db-instance-class db.t3.micro \
  --engine postgres \
  --engine-version 14.7 \
  --master-username postgres \
  --master-user-password <YourPassword123!> \
  --allocated-storage 20 \
  --no-multi-az \
  --publicly-accessible \
  --db-subnet-group-name <my-subnet-group>

# Wait until instance is available (takes ~5 min)
aws rds wait db-instance-available \
  --db-instance-identifier <my-mysql-db>
```

---

## Describe & Connect

```bash
# List all RDS instances
aws rds describe-db-instances

# Get endpoint to connect to
aws rds describe-db-instances \
  --db-instance-identifier <my-mysql-db> \
  --query "DBInstances[0].Endpoint.Address" \
  --output text

# Connect via MySQL CLI
mysql -h <endpoint> -u admin -p

# Connect via psql (PostgreSQL)
psql -h <endpoint> -U postgres -d postgres
```

---

## Snapshots & Backups

```bash
# Create a manual snapshot
aws rds create-db-snapshot \
  --db-instance-identifier <my-mysql-db> \
  --db-snapshot-identifier <my-snapshot-$(date +%Y%m%d)>

# List all snapshots
aws rds describe-db-snapshots

# Restore a DB from a snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier <restored-db> \
  --db-snapshot-identifier <my-snapshot>

# Delete a snapshot
aws rds delete-db-snapshot \
  --db-snapshot-identifier <my-snapshot>
```

---

## Modify & Delete

```bash
# Modify instance class (e.g., upgrade size)
aws rds modify-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --db-instance-class db.t3.small \
  --apply-immediately

# Enable Multi-AZ for high availability
aws rds modify-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --multi-az \
  --apply-immediately

# Delete RDS instance (with final snapshot)
aws rds delete-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --final-db-snapshot-identifier <my-final-snapshot>

# Delete RDS instance (WITHOUT final snapshot)
aws rds delete-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --skip-final-snapshot
```
