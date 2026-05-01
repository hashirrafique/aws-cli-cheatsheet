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
# Create a DB subnet group — RDS needs to know which subnets to use
# You need at least 2 subnets in DIFFERENT availability zones
aws rds create-db-subnet-group \
  --db-subnet-group-name <my-subnet-group> \
  --db-subnet-group-description "My DB Subnet Group" \
  --subnet-ids <subnet-id-1> <subnet-id-2>

# List all existing subnet groups
aws rds describe-db-subnet-groups
```

---

## Create Database

```bash
# Create a MySQL 8.0 database instance (Free Tier eligible with db.t3.micro)
# --db-instance-identifier: unique name for this DB instance
# --db-instance-class db.t3.micro: smallest/cheapest instance size
# --engine mysql: use MySQL database engine
# --master-username: the admin/root username
# --allocated-storage 20: disk size in GB (20 GB minimum for MySQL)
# --no-multi-az: single availability zone (cheaper, not HA)
# --publicly-accessible: can be reached from outside AWS (for dev)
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

# Create a PostgreSQL 14 database instance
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

# Block the terminal and wait until the DB is ready to use (takes ~5 minutes)
aws rds wait db-instance-available \
  --db-instance-identifier <my-mysql-db>
```

---

## Describe & Connect

```bash
# List all RDS instances and their current status
aws rds describe-db-instances

# Get ONLY the endpoint (hostname) needed to connect to the database
aws rds describe-db-instances \
  --db-instance-identifier <my-mysql-db> \
  --query "DBInstances[0].Endpoint.Address" \
  --output text

# Connect using MySQL command-line client
# -h: hostname (endpoint from above)
# -u: username
# -p: prompt for password
mysql -h <endpoint> -u admin -p

# Connect using PostgreSQL command-line client
psql -h <endpoint> -U postgres -d postgres
```

---

## Snapshots & Backups

```bash
# Manually create a backup snapshot of the database right now
aws rds create-db-snapshot \
  --db-instance-identifier <my-mysql-db> \
  --db-snapshot-identifier <my-snapshot-$(date +%Y%m%d)>

# List all manual and automatic snapshots
aws rds describe-db-snapshots

# Create a new DB instance from an existing snapshot (disaster recovery)
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier <restored-db> \
  --db-snapshot-identifier <my-snapshot>

# Delete a specific snapshot to save storage costs
aws rds delete-db-snapshot \
  --db-snapshot-identifier <my-snapshot>
```

---

## Modify & Delete

```bash
# Upgrade the instance to a larger/faster class
# --apply-immediately: apply now (brief downtime) vs next maintenance window
aws rds modify-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --db-instance-class db.t3.small \
  --apply-immediately

# Enable Multi-AZ for automatic failover to a standby in another AZ
aws rds modify-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --multi-az \
  --apply-immediately

# Delete the DB and take a final backup snapshot before deletion
aws rds delete-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --final-db-snapshot-identifier <my-final-snapshot>

# Delete the DB WITHOUT taking any final backup (no recovery possible!)
aws rds delete-db-instance \
  --db-instance-identifier <my-mysql-db> \
  --skip-final-snapshot
```
