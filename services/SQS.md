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
# Create a standard queue (high throughput, at-least-once delivery, unordered)
aws sqs create-queue --queue-name <my-queue>

# Create a FIFO queue — messages are delivered in strict order, exactly once
# FIFO queue names MUST end with .fifo
# ContentBasedDeduplication: auto-detects duplicate messages using content hash
aws sqs create-queue \
  --queue-name <my-queue.fifo> \
  --attributes FifoQueue=true,ContentBasedDeduplication=true

# List all queues (returns URLs, not names)
aws sqs list-queues

# Get the full URL of a queue (needed for all send/receive operations)
aws sqs get-queue-url --queue-name <my-queue>

# Delete a queue permanently (all messages inside are also deleted)
aws sqs delete-queue \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue>
```

---

## Send Messages

```bash
# Send a single text message to the queue
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Hello, this is a test message!"

# Send a message that stays hidden for 30 seconds before becoming visible
# --delay-seconds: message won't be processed until delay expires
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Delayed message" \
  --delay-seconds 30

# Send a message with custom metadata attributes (key-value pairs)
aws sqs send-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --message-body "Message with attributes" \
  --message-attributes '{"Author":{"DataType":"String","StringValue":"John"}}'

# Send up to 10 messages in a single API call (more efficient, saves cost)
aws sqs send-message-batch \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --entries '[{"Id":"1","MessageBody":"First"},{"Id":"2","MessageBody":"Second"}]'
```

---

## Receive & Delete Messages

```bash
# Poll the queue for new messages (up to 10 at a time)
# --wait-time-seconds 20: long-polling — waits up to 20 sec for messages (more efficient)
aws sqs receive-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --max-number-of-messages 10 \
  --wait-time-seconds 20

# Receive messages and print only the text body (not full JSON)
aws sqs receive-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --query "Messages[*].Body" \
  --output text

# Delete a message after successfully processing it
# --receipt-handle: a unique token you get when receiving a message (proves you received it)
aws sqs delete-message \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --receipt-handle <receipt-handle-from-receive>

# Delete ALL messages from the queue at once (cannot be undone)
aws sqs purge-queue \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue>
```

---

## Queue Attributes

```bash
# Get all queue settings (message count, visibility timeout, retention, etc.)
aws sqs get-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attribute-names All

# Set visibility timeout: how long a received message stays hidden from other consumers
# 60 seconds means: after receiving, others can't see it for 1 minute
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes VisibilityTimeout=60

# Set how long unprocessed messages are kept before auto-deletion
# 86400 seconds = 1 day | max = 1209600 (14 days)
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes MessageRetentionPeriod=86400
```

---

## Dead Letter Queues

```bash
# Create a Dead Letter Queue (DLQ) — receives messages that failed processing repeatedly
aws sqs create-queue --queue-name <my-dlq>

# Get the ARN of the DLQ (needed to link it to the main queue)
aws sqs get-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-dlq> \
  --attribute-names QueueArn

# Link the DLQ to the main queue
# maxReceiveCount=3: after failing 3 times, the message moves to DLQ
aws sqs set-queue-attributes \
  --queue-url https://sqs.<region>.amazonaws.com/<account-id>/<my-queue> \
  --attributes '{
    "RedrivePolicy": "{\"deadLetterTargetArn\":\"arn:aws:sqs:<region>:<account-id>:<my-dlq>\",\"maxReceiveCount\":\"3\"}"
  }'
```
