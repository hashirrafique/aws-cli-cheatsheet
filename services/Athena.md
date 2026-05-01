# 🔍 Athena — Query S3 Data with SQL

> Run SQL queries directly on data stored in S3 — no database server needed.

---

## 📋 Table of Contents
- [Setup](#setup)
- [Databases & Tables](#databases--tables)
- [Run Queries](#run-queries)
- [Query Results](#query-results)

---

## Setup

```bash
# Athena stores query results in an S3 bucket — configure this first
# Replace with your own output S3 bucket
aws athena update-work-group \
  --work-group primary \
  --configuration ResultConfiguration={OutputLocation=s3://<my-results-bucket>/athena/}

# Create a dedicated Athena workgroup for a team or project
aws athena create-work-group \
  --name <my-workgroup> \
  --configuration '{
    "ResultConfiguration": {
      "OutputLocation": "s3://<my-results-bucket>/athena/"
    },
    "EnforceWorkGroupConfiguration": true
  }'

# List all workgroups
aws athena list-work-groups
```

---

## Databases & Tables

```bash
# Create a new database (schema) in Athena's data catalog
aws athena start-query-execution \
  --query-string "CREATE DATABASE mydb" \
  --work-group primary \
  --query-execution-context Database=default

# Create a table pointing at S3 data (CSV format example)
# Athena doesn't move data — it reads directly from S3
aws athena start-query-execution \
  --query-string "CREATE EXTERNAL TABLE mydb.events (
    event_id STRING,
    event_name STRING,
    user_id STRING,
    created_at STRING
  )
  ROW FORMAT SERDE 'org.apache.hadoop.hive.serde2.OpenCSVSerde'
  LOCATION 's3://<my-data-bucket>/events/'
  TBLPROPERTIES ('has_encrypted_data'='false')" \
  --work-group primary \
  --query-execution-context Database=mydb

# Create a table for JSON data from CloudTrail logs
aws athena start-query-execution \
  --query-string "CREATE EXTERNAL TABLE mydb.cloudtrail_logs
  PARTITIONED BY (region STRING, year STRING, month STRING, day STRING)
  ROW FORMAT SERDE 'com.amazon.emr.hive.serde.CloudTrailSerde'
  STORED AS INPUTFORMAT 'com.amazon.emr.cloudtrail.CloudTrailInputFormat'
  OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat'
  LOCATION 's3://<my-cloudtrail-bucket>/AWSLogs/<account-id>/CloudTrail/'" \
  --work-group primary \
  --query-execution-context Database=mydb

# List all databases in the data catalog
aws athena list-databases --catalog-name AwsDataCatalog

# List all tables in a database
aws athena list-table-metadata \
  --catalog-name AwsDataCatalog \
  --database-name mydb
```

---

## Run Queries

```bash
# Execute a SQL query and get back a query execution ID
# Queries run asynchronously — you get results after polling the status
aws athena start-query-execution \
  --query-string "SELECT event_name, COUNT(*) as count FROM mydb.events GROUP BY event_name ORDER BY count DESC LIMIT 10" \
  --work-group primary \
  --query-execution-context Database=mydb

# Run a query with a specific output location
aws athena start-query-execution \
  --query-string "SELECT * FROM mydb.events WHERE user_id = 'user-123' LIMIT 100" \
  --result-configuration OutputLocation=s3://<my-results-bucket>/my-query/ \
  --query-execution-context Database=mydb

# Named queries (saved queries you can reuse later)
aws athena create-named-query \
  --name "TopEvents" \
  --database mydb \
  --query-string "SELECT event_name, COUNT(*) FROM events GROUP BY event_name"

# List saved named queries
aws athena list-named-queries
```

---

## Query Results

```bash
# Check if a query has finished (state: QUEUED, RUNNING, SUCCEEDED, FAILED)
aws athena get-query-execution \
  --query-execution-id <query-execution-id>

# Wait and get query results after it succeeds
aws athena get-query-results \
  --query-execution-id <query-execution-id>

# List recent query executions
aws athena list-query-executions

# Stop a running query
aws athena stop-query-execution \
  --query-execution-id <query-execution-id>
```
