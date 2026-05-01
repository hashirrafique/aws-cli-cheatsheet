# 📡 Kinesis — Real-Time Data Streaming

> Ingest, process, and analyze streaming data in real time.

---

## 📋 Table of Contents
- [Data Streams](#data-streams)
- [Put & Get Records](#put--get-records)
- [Firehose (Delivery Streams)](#firehose-delivery-streams)
- [Data Analytics](#data-analytics)

---

## Data Streams

```bash
# Create a Kinesis Data Stream (like a real-time pipeline for events)
# --shard-count 1: each shard handles 1 MB/s in, 2 MB/s out
aws kinesis create-stream \
  --stream-name <my-stream> \
  --shard-count 1

# Wait until the stream is active and ready to use
aws kinesis wait stream-exists --stream-name <my-stream>

# Get full info about a stream (shards, status, retention period, etc.)
aws kinesis describe-stream --stream-name <my-stream>

# List all Kinesis data streams
aws kinesis list-streams

# Increase shard count (scale up throughput — each shard = 1 MB/s)
aws kinesis update-shard-count \
  --stream-name <my-stream> \
  --target-shard-count 4 \
  --scaling-type UNIFORM_SCALING

# Change data retention period (default: 24h, max: 8760h = 365 days)
aws kinesis increase-stream-retention-period \
  --stream-name <my-stream> \
  --retention-period-hours 48

# Delete a stream permanently
aws kinesis delete-stream --stream-name <my-stream>
```

---

## Put & Get Records

```bash
# Send (publish) a single record to the stream
# --partition-key: determines which shard receives this record
# --data: must be base64 encoded (wraps the actual JSON payload)
aws kinesis put-record \
  --stream-name <my-stream> \
  --partition-key "user-123" \
  --data "$(echo '{"event":"page_view","user":"user-123"}' | base64)"

# Send multiple records in one API call (more efficient, saves cost)
aws kinesis put-records \
  --stream-name <my-stream> \
  --records '[
    {"Data": "'$(echo "event1" | base64)'", "PartitionKey": "key1"},
    {"Data": "'$(echo "event2" | base64)'", "PartitionKey": "key2"}
  ]'

# Step 1: Get the shard iterator (a cursor to start reading from)
# --shard-iterator-type TRIM_HORIZON: start reading from the very beginning
aws kinesis get-shard-iterator \
  --stream-name <my-stream> \
  --shard-id shardId-000000000000 \
  --shard-iterator-type TRIM_HORIZON

# Step 2: Read records using the shard iterator
# Returns records + a NextShardIterator to continue reading
aws kinesis get-records \
  --shard-iterator <shard-iterator-from-above> \
  --limit 100
```

---

## Firehose (Delivery Streams)

```bash
# Create a Firehose delivery stream that loads data directly to S3
# Firehose automatically batches, compresses, and delivers data — no consumer needed
aws firehose create-delivery-stream \
  --delivery-stream-name <my-firehose> \
  --delivery-stream-type DirectPut \
  --s3-destination-configuration '{
    "RoleARN": "arn:aws:iam::<account-id>:role/firehose-role",
    "BucketARN": "arn:aws:s3:::<my-bucket>",
    "Prefix": "raw-data/",
    "BufferingHints": {"SizeInMBs": 5, "IntervalInSeconds": 60},
    "CompressionFormat": "GZIP"
  }'

# Send data to Firehose (it automatically delivers to S3/Redshift/etc.)
aws firehose put-record \
  --delivery-stream-name <my-firehose> \
  --record Data="$(echo '{"event":"click","user":"123"}' | base64)"

# List Firehose delivery streams
aws firehose list-delivery-streams

# Describe a delivery stream
aws firehose describe-delivery-stream \
  --delivery-stream-name <my-firehose>

# Delete a delivery stream
aws firehose delete-delivery-stream \
  --delivery-stream-name <my-firehose>
```

---

## Data Analytics

```bash
# Create a Kinesis Data Analytics application (SQL on streaming data)
aws kinesisanalytics create-application \
  --application-name <my-analytics-app> \
  --application-description "Real-time analytics"

# Start a Kinesis Analytics application
aws kinesisanalytics start-application \
  --application-name <my-analytics-app> \
  --input-configurations Id=1.1,InputStartingPositionConfiguration={InputStartingPosition=NOW}

# List all analytics applications
aws kinesisanalytics list-applications

# Stop an analytics application
aws kinesisanalytics stop-application \
  --application-name <my-analytics-app>
```
