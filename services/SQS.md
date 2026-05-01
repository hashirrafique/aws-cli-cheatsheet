# 📨 SQS — Simple Queue Service

> Create and manage message queues for decoupled applications.

---

## 📋 Table of Contents
- [Create Queues](#create-queues)
- [Send Messages](#send-messages)
- [Receive & Delete Messages](#receive--delete-messages)
- [Queue Attributes](#queue-attributes)
- [Dead Letter Queues](#dead-letter-queues)

---

## Create Queues

```bash
# Create a standard queue
aws sqs create-queue --queue-name <my-queue>

# Create a FIFO queue (ordered, exactly-once)
aws sqs create-queue \
  --queue-name <my-queue.fifo> \
  --attributes FifoQueue=true,ContentBasedDeduplication=true

# List all queues
aws sqs list-queues

# Get queue URL (needed for most operations)
aws sqs get-queue-url --queue-name <my-queue>

# Delete a queue
aws sqs delete-queue \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue>
```

---

## Send Messages

```bash
# Send a simple message
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Hello, this is a test message!"

# Send a message with delay (seconds)
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Delayed message" \
  --delay-seconds 30

# Send a message with attributes
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Message with attributes" \
  --message-attributes '{"Author":{"DataType":"String","StringValue":"John"}}'

# Send batch messages (up to 10)
aws sqs send-message-batch \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --entries '[{"Id":"1","MessageBody":"First"},{"Id":"2","MessageBody":"Second"}]'
```

---

## Receive & Delete Messages

```bash
# Receive messages (up to 10 at a time)
aws sqs receive-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --max-number-of-messages 10 \
  --wait-time-seconds 20

# Receive and print just the message body
aws sqs receive-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --query "Messages[*].Body" \
  --output text

# Delete a message (after processing)
aws sqs delete-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --receipt-handle <receipt-handle-from-receive>

# Purge all messages from a queue
aws sqs purge-queue \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue>
```

---

## Queue Attributes

```bash
# Get queue attributes (message count, visibility timeout, etc.)
aws sqs get-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attribute-names All

# Set visibility timeout (seconds a message is hidden after received)
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes VisibilityTimeout=60

# Set message retention period (in seconds, max 14 days = 1209600)
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes MessageRetentionPeriod=86400
```

---

## Dead Letter Queues

```bash
# Create a dead letter queue
aws sqs create-queue --queue-name <my-dlq>

# Get DLQ ARN
aws sqs get-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-dlq> \
  --attribute-names QueueArn

# Attach DLQ to main queue (after 3 failed receives)
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:<region>:<account-id>:<my-dlq>\",\"maxReceiveCount\":\"3\"}"
  }'
```
