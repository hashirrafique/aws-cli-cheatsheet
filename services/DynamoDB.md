# 🗃️ DynamoDB — NoSQL Database

> Create and manage fast, flexible NoSQL tables at any scale.

---

## 📋 Table of Contents
- [Tables](#tables)
- [Items (CRUD)](#items-crud)
- [Queries & Scans](#queries--scans)
- [Indexes](#indexes)
- [Backups](#backups)

---

## Tables

```bash
# Create a table with a simple primary key
aws dynamodb create-table \
  --table-name <Users> \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Create a table with partition + sort key
aws dynamodb create-table \
  --table-name <Orders> \
  --attribute-definitions \
    AttributeName=CustomerId,AttributeType=S \
    AttributeName=OrderDate,AttributeType=S \
  --key-schema \
    AttributeName=CustomerId,KeyType=HASH \
    AttributeName=OrderDate,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# List all tables
aws dynamodb list-tables

# Describe a table
aws dynamodb describe-table --table-name <Users>

# Wait until table is active
aws dynamodb wait table-exists --table-name <Users>

# Delete a table
aws dynamodb delete-table --table-name <Users>
```

---

## Items (CRUD)

```bash
# Put (insert/replace) an item
aws dynamodb put-item \
  --table-name <Users> \
  --item '{
    "UserId": {"S": "user-001"},
    "Name": {"S": "John Doe"},
    "Email": {"S": "john@example.com"},
    "Age": {"N": "28"}
  }'

# Get a single item by primary key
aws dynamodb get-item \
  --table-name <Users> \
  --key '{"UserId": {"S": "user-001"}}'

# Update an item (add/modify attributes)
aws dynamodb update-item \
  --table-name <Users> \
  --key '{"UserId": {"S": "user-001"}}' \
  --update-expression "SET #n = :name, Age = :age" \
  --expression-attribute-names '{"#n": "Name"}' \
  --expression-attribute-values '{":name": {"S": "Jane Doe"}, ":age": {"N": "29"}}'

# Delete an item
aws dynamodb delete-item \
  --table-name <Users> \
  --key '{"UserId": {"S": "user-001"}}'
```

---

## Queries & Scans

```bash
# Scan entire table (returns all items)
aws dynamodb scan --table-name <Users>

# Scan with a filter
aws dynamodb scan \
  --table-name <Users> \
  --filter-expression "Age > :min_age" \
  --expression-attribute-values '{":min_age": {"N": "25"}}'

# Query by partition key
aws dynamodb query \
  --table-name <Orders> \
  --key-condition-expression "CustomerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "customer-123"}}'

# Query with sort key range
aws dynamodb query \
  --table-name <Orders> \
  --key-condition-expression "CustomerId = :cid AND OrderDate BETWEEN :start AND :end" \
  --expression-attribute-values '{
    ":cid": {"S": "customer-123"},
    ":start": {"S": "2024-01-01"},
    ":end": {"S": "2024-12-31"}
  }'

# Count items in a table
aws dynamodb scan --table-name <Users> --select COUNT
```

---

## Indexes

```bash
# Create a Global Secondary Index (GSI) when creating a table
aws dynamodb create-table \
  --table-name <Products> \
  --attribute-definitions \
    AttributeName=ProductId,AttributeType=S \
    AttributeName=Category,AttributeType=S \
  --key-schema AttributeName=ProductId,KeyType=HASH \
  --global-secondary-indexes '[{
    "IndexName": "CategoryIndex",
    "KeySchema": [{"AttributeName": "Category", "KeyType": "HASH"}],
    "Projection": {"ProjectionType": "ALL"}
  }]' \
  --billing-mode PAY_PER_REQUEST

# Query using a GSI
aws dynamodb query \
  --table-name <Products> \
  --index-name CategoryIndex \
  --key-condition-expression "Category = :cat" \
  --expression-attribute-values '{":cat": {"S": "Electronics"}}'
```

---

## Backups

```bash
# Create an on-demand backup
aws dynamodb create-backup \
  --table-name <Users> \
  --backup-name "Users-Backup-$(date +%Y%m%d)"

# List backups
aws dynamodb list-backups

# Restore a table from a backup
aws dynamodb restore-table-from-backup \
  --target-table-name <Users-Restored> \
  --backup-arn arn:aws:dynamodb:<region>:<account-id>:table/Users/backup/<backup-id>

# Enable Point-in-Time Recovery
aws dynamodb update-continuous-backups \
  --table-name <Users> \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true
```
