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
# Create an SNS topic — a channel that messages are published to
# Subscribers receive all messages published to the topic
aws sns create-topic --name <my-topic>

# List all SNS topics in your account (returns ARNs)
aws sns list-topics

# Get detailed info about a topic (delivery policy, subscriptions count, etc.)
aws sns get-topic-attributes \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>

# Delete a topic and cancel all its subscriptions
aws sns delete-topic \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>
```

---

## Subscriptions

```bash
# Subscribe an email address to receive notifications
# The email address will get a confirmation email — must click to confirm!
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol email \
  --notification-endpoint your@email.com

# Subscribe a phone number to receive SMS text messages
# Phone number must be in E.164 format: +[country code][number]
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol sms \
  --notification-endpoint +1234567890

# Subscribe an SQS queue — messages go into the queue for async processing
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol sqs \
  --notification-endpoint arn:aws:sqs:<region>:<account-id>:<queue-name>

# Subscribe a Lambda function — SNS will invoke it with each message
aws sns subscribe \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --protocol lambda \
  --notification-endpoint arn:aws:lambda:<region>:<account-id>:function:<my-function>

# List all subscribers for a specific topic
aws sns list-subscriptions-by-topic \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic>

# Remove a subscriber from a topic
aws sns unsubscribe \
  --subscription-arn arn:aws:sns:<region>:<account-id>:<my-topic>:<subscription-id>
```

---

## Publish Messages

```bash
# Send a message to ALL subscribers of a topic at once
# --subject: used for email subscribers as the email subject line
aws sns publish \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --message "Hello! This is a test notification." \
  --subject "Test Alert"

# Send an SMS directly to a phone number (no topic needed)
# Useful for OTPs, alerts, etc.
aws sns publish \
  --phone-number +1234567890 \
  --message "Your OTP is: 123456"

# Send different messages to different subscriber types
# --message-structure json: enables per-protocol custom messages
aws sns publish \
  --topic-arn arn:aws:sns:<region>:<account-id>:<my-topic> \
  --message-structure json \
  --message '{"default":"Default message","email":"Email message","sms":"SMS message"}'
```
