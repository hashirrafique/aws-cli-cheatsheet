# 🔔 SNS — Simple Notification Service

> Send email, SMS, push notifications, and trigger Lambda/SQS.

---

## 📋 Table of Contents
- [Topics](#topics)
- [Subscriptions](#subscriptions)
- [Publish Messages](#publish-messages)

---

## Topics

```bash
# Create an SNS topic
aws sns create-topic --name <my-topic>

# List all topics
aws sns list-topics

# Get topic attributes
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>

# Delete a topic
aws sns delete-topic \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>
```

---

## Subscriptions

```bash
# Subscribe an email address
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol email \
  --notification-endpoint your@email.com

# Subscribe an SMS (phone number)
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol sms \
  --notification-endpoint +1234567890

# Subscribe an SQS queue
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:<region>:<account-id>:<queue-name>

# Subscribe a Lambda function
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol lambda \
  --notification-endpoint arn:aws:lambda:<region>:<account-id>:function:<my-function>

# List subscriptions for a topic
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>

# Unsubscribe
aws sns unsubscribe \
  --subscription-arn arn:aws:sns:<region>:<account-id>:<my-topic>:<subscription-id>
```

---

## Publish Messages

```bash
# Send a message to a topic
aws sns publish \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --message "Hello! This is a test notification." \
  --subject "Test Alert"

# Send an SMS directly (without a topic)
aws sns publish \
  --phone-number +1234567890 \
  --message "Your OTP is: 123456"

# Send a structured message (different per protocol)
aws sns publish \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --message-structure json \
  --message '{"default":"Default message","email":"Email message","sms":"SMS message"}'
```
