# 🗃️ DynamoDB — NoSQL Database

> Create and manage fast, flexible NoSQL tables at any scale. No SQL needed — uses simple key-value and JSON-style storage.

---

## 📋 Table of Contents
- [Tables](#tables)
- [Items (CRUD)](#items-crud)
- [Queries & Scans](#queries--scans)
- [Indexes](#indexes)
- [Backups](#backups)

---

## 🔑 DynamoDB Data Types Quick Reference
| Type Code | Meaning | Example |
|-----------|---------|---------|
| `S` | String | `{"S": "hello"}` |
| `N` | Number | `{"N": "42"}` |
| `BOOL` | Boolean | `{"BOOL": true}` |
| `L` | List (array) | `{"L": [{"S": "a"}, {"S": "b"}]}` |
| `M` | Map (object) | `{"M": {"key": {"S": "value"}}}` |
| `NULL` | Null value | `{"NULL": true}` |

---

## Tables

```bash
# Create a table with a simple primary key (just a partition key)
# --table-name: name of the table (replace <Users> with your table name)
# AttributeType=S means the key is a String (N=Number, B=Binary)
# KeyType=HASH means this is the partition key (used to distribute data)
# --billing-mode PAY_PER_REQUEST: pay only for what you use (no pre-provisioning)
aws dynamodb create-table \
  --table-name Users \
  --attribute-definitions AttributeName=UserId,AttributeType=S \
  --key-schema AttributeName=UserId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST

# Create a table with BOTH a partition key AND a sort key
# HASH = partition key (groups related items together)
# RANGE = sort key (orders items within a partition, enables range queries)
# e.g., CustomerId groups all orders for a customer, OrderDate sorts them by date
aws dynamodb create-table \
  --table-name Orders \
  --attribute-definitions \
    AttributeName=CustomerId,AttributeType=S \
    AttributeName=OrderDate,AttributeType=S \
  --key-schema \
    AttributeName=CustomerId,KeyType=HASH \
    AttributeName=OrderDate,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST

# List all DynamoDB tables in your account
aws dynamodb list-tables

# Get full details about a table (size, item count, key schema, etc.)
aws dynamodb describe-table --table-name Users

# Wait (block terminal) until the table status is ACTIVE and ready to use
aws dynamodb wait table-exists --table-name Users

# Permanently delete a table and ALL its data (cannot be undone!)
aws dynamodb delete-table --table-name Users
```

---

## Items (CRUD)

```bash
# PUT: Insert a new item OR completely replace an existing one with the same key
# Each attribute needs a type code: "S"=String, "N"=Number (numbers are strings!)
aws dynamodb put-item \
  --table-name Users \
  --item '{
    "UserId": {"S": "user-001"},
    "Name":   {"S": "John Doe"},
    "Email":  {"S": "john@example.com"},
    "Age":    {"N": "28"}
  }'

# GET: Retrieve a single specific item by its primary key
# You must provide the exact key — cannot get items by non-key attributes here
aws dynamodb get-item \
  --table-name Users \
  --key '{"UserId": {"S": "user-001"}}'

# UPDATE: Modify specific attributes of an existing item (does NOT replace the whole item)
# SET #n = :name  means  set the "Name" attribute to the value of :name
# We use #n instead of Name because "Name" is a reserved word in DynamoDB
# --expression-attribute-names: maps #aliases to actual attribute names
# --expression-attribute-values: maps :placeholders to actual values
aws dynamodb update-item \
  --table-name Users \
  --key '{"UserId": {"S": "user-001"}}' \
  --update-expression "SET #n = :name, Age = :age" \
  --expression-attribute-names '{"#n": "Name"}' \
  --expression-attribute-values '{":name": {"S": "Jane Doe"}, ":age": {"N": "29"}}'

# DELETE: Remove a single item permanently using its primary key
aws dynamodb delete-item \
  --table-name Users \
  --key '{"UserId": {"S": "user-001"}}'
```

---

## Queries & Scans

> ⚠️ **Scan vs Query:** Scan reads the ENTIRE table (slow, expensive on large tables). Query reads only items matching a partition key (fast, efficient). Always prefer Query over Scan when possible.

```bash
# SCAN: Read all items in the table — useful for small tables or one-off data exports
aws dynamodb scan --table-name Users

# SCAN with a filter: still reads everything but only returns matching rows
# Use for occasional admin tasks, NOT for your main app queries
aws dynamodb scan \
  --table-name Users \
  --filter-expression "Age > :min_age" \
  --expression-attribute-values '{":min_age": {"N": "25"}}'

# QUERY: Efficiently fetch all orders for a specific customer (uses the index)
# This is much faster than Scan — it directly goes to the right partition
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "CustomerId = :cid" \
  --expression-attribute-values '{":cid": {"S": "customer-123"}}'

# QUERY with sort key range: get all orders from a date range for one customer
# BETWEEN is inclusive on both ends
aws dynamodb query \
  --table-name Orders \
  --key-condition-expression "CustomerId = :cid AND OrderDate BETWEEN :start AND :end" \
  --expression-attribute-values '{
    ":cid":   {"S": "customer-123"},
    ":start": {"S": "2024-01-01"},
    ":end":   {"S": "2024-12-31"}
  }'

# Count total number of items in a table without fetching the data
# --select COUNT: returns only the count, not the actual items
aws dynamodb scan --table-name Users --select COUNT

# Limit results and paginate (DynamoDB returns max 1MB per call)
aws dynamodb scan \
  --table-name Users \
  --limit 20
```

---

## Indexes

```bash
# Create a table with a Global Secondary Index (GSI)
# A GSI is like an extra table view with a DIFFERENT partition key
# This lets you query by Category even though the main key is ProductId
# ProjectionType=ALL: copy all attributes into the index (uses more storage)
aws dynamodb create-table \
  --table-name Products \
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

# Query using the GSI (--index-name specifies which index to use)
# This gets all products in the "Electronics" category — very fast!
aws dynamodb query \
  --table-name Products \
  --index-name CategoryIndex \
  --key-condition-expression "Category = :cat" \
  --expression-attribute-values '{":cat": {"S": "Electronics"}}'
```

---

## Backups

```bash
# Create a manual on-demand backup (snapshot of the entire table right now)
aws dynamodb create-backup \
  --table-name Users \
  --backup-name "Users-Backup-$(date +%Y%m%d)"

# List all backups (manual and auto)
aws dynamodb list-backups

# Restore the table from a backup into a NEW table (original is untouched)
aws dynamodb restore-table-from-backup \
  --target-table-name Users-Restored \
  --backup-arn arn:aws:dynamodb:<region>:<account-id>:table/Users/backup/<backup-id>

# Delete a specific backup (to free up storage)
aws dynamodb delete-backup \
  --backup-arn arn:aws:dynamodb:<region>:<account-id>:table/Users/backup/<backup-id>

# Enable Point-in-Time Recovery (PITR): restore to ANY second in the last 35 days
aws dynamodb update-continuous-backups \
  --table-name Users \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true

# Restore from PITR to a specific time (e.g., 5 minutes before an accidental delete)
aws dynamodb restore-table-to-point-in-time \
  --source-table-name Users \
  --target-table-name Users-Recovered \
  --restore-date-time "2024-06-15T10:49:00Z"
```
