# 📧 SES — Simple Email Service

> Send transactional emails, marketing emails, and verify domains.

---

## 📋 Table of Contents
- [Verify Identities](#verify-identities)
- [Send Emails](#send-emails)
- [Email Templates](#email-templates)
- [Configuration Sets](#configuration-sets)
- [Suppression List](#suppression-list)

---

## Verify Identities

```bash
# Verify an email address (you'll receive a confirmation email to click)
# Must verify before you can send FROM this address in sandbox mode
aws sesv2 create-email-identity \
  --email-identity your@email.com

# Verify an entire domain (allows sending from any @yourdomain.com address)
# Returns DNS records you must add to your domain registrar
aws sesv2 create-email-identity \
  --email-identity example.com

# List all verified email identities and domains
aws sesv2 list-email-identities

# Check verification status of an identity
aws sesv2 get-email-identity \
  --email-identity your@email.com

# Delete a verified identity
aws sesv2 delete-email-identity \
  --email-identity your@email.com
```

---

## Send Emails

```bash
# Send a simple plain text email
# Both from-address and to-address must be verified in sandbox mode
aws sesv2 send-email \
  --from-email-address sender@example.com \
  --destination ToAddresses=recipient@example.com \
  --content '{
    "Simple": {
      "Subject": {"Data": "Hello from AWS SES!"},
      "Body": {"Text": {"Data": "This is a test email sent via AWS CLI."}}
    }
  }'

# Send an HTML email (with rich formatting)
aws sesv2 send-email \
  --from-email-address sender@example.com \
  --destination ToAddresses=recipient@example.com \
  --content '{
    "Simple": {
      "Subject": {"Data": "Welcome to our app!"},
      "Body": {
        "Html": {"Data": "<h1>Welcome!</h1><p>Thanks for signing up.</p>"},
        "Text": {"Data": "Welcome! Thanks for signing up."}
      }
    }
  }'

# Send to multiple recipients at once
aws sesv2 send-email \
  --from-email-address sender@example.com \
  --destination 'ToAddresses=user1@example.com,CcAddresses=manager@example.com' \
  --content '{
    "Simple": {
      "Subject": {"Data": "Team Update"},
      "Body": {"Text": {"Data": "Here is the weekly update."}}
    }
  }'
```

---

## Email Templates

```bash
# Create a reusable email template with variables (e.g., {{name}})
aws sesv2 create-email-template \
  --template-name WelcomeEmail \
  --template-content '{
    "Subject": "Welcome, {{name}}!",
    "Html": "<h1>Hi {{name}},</h1><p>Welcome to {{appName}}!</p>",
    "Text": "Hi {{name}}, Welcome to {{appName}}!"
  }'

# List all templates
aws sesv2 list-email-templates

# Send an email using a template with custom data substituted in
aws sesv2 send-email \
  --from-email-address sender@example.com \
  --destination ToAddresses=john@example.com \
  --content '{
    "Template": {
      "TemplateName": "WelcomeEmail",
      "TemplateData": "{\"name\":\"John\",\"appName\":\"MyApp\"}"
    }
  }'

# Delete a template
aws sesv2 delete-email-template --template-name WelcomeEmail
```

---

## Configuration Sets

```bash
# Create a configuration set — used to track email events (opens, clicks, bounces)
aws sesv2 create-configuration-set \
  --configuration-set-name <my-config-set>

# Add an SNS destination to receive email event notifications
aws sesv2 create-configuration-set-event-destination \
  --configuration-set-name <my-config-set> \
  --event-destination-name MySNSDestination \
  --event-destination '{
    "Enabled": true,
    "MatchingEventTypes": ["BOUNCE","COMPLAINT","DELIVERY"],
    "SnsDestination": {"TopicArn": "arn:aws:sns:<region>:<account-id>:<topic>"}
  }'

# List configuration sets
aws sesv2 list-configuration-sets
```

---

## Suppression List

```bash
# Check if an email is on the suppression list (bounced/complained before)
aws sesv2 get-suppressed-destination \
  --email-address bounced@example.com

# List all suppressed email addresses
aws sesv2 list-suppressed-destinations

# Remove an address from the suppression list
aws sesv2 delete-suppressed-destination \
  --email-address bounced@example.com

# Check your sending quota (how many emails/day you can send)
aws sesv2 get-send-quota
```
