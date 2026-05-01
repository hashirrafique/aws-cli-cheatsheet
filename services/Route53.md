# 🌍 Route 53 — DNS Management

> Manage domain names, hosted zones, and DNS records.

---

## 📋 Table of Contents
- [Hosted Zones](#hosted-zones)
- [DNS Records](#dns-records)
- [Health Checks](#health-checks)

---

## Hosted Zones

```bash
# Create a hosted zone for your domain
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference "$(date +%s)"

# List all hosted zones
aws route53 list-hosted-zones

# Get hosted zone details
aws route53 get-hosted-zone --id <hosted-zone-id>

# Delete a hosted zone (must delete all records first)
aws route53 delete-hosted-zone --id <hosted-zone-id>
```

---

## DNS Records

```bash
# Create an A record (domain → IP address)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "1.2.3.4"}]
      }
    }]
  }'

# Create a CNAME record (alias)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "CNAME",
        "TTL": 300,
        "ResourceRecords": [{"Value": "myapp.us-east-1.elb.amazonaws.com"}]
      }
    }]
  }'

# Create an Alias record (for AWS resources like ELB, CloudFront)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "<elb-hosted-zone-id>",
          "DNSName": "myapp.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# Delete a DNS record (use UPSERT to update existing)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "1.2.3.4"}]
      }
    }]
  }'

# List all DNS records in a zone
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id>
```

---

## Health Checks

```bash
# Create an HTTP health check
aws route53 create-health-check \
  --caller-reference "$(date +%s)" \
  --health-check-config '{
    "IPAddress": "1.2.3.4",
    "Port": 80,
    "Type": "HTTP",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "www.example.com",
    "RequestInterval": 30,
    "FailureThreshold": 3
  }'

# List health checks
aws route53 list-health-checks

# Delete a health check
aws route53 delete-health-check --health-check-id <health-check-id>
```
