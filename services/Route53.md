# 🌍 Route 53 — DNS Management

> Manage domain names, create DNS records, and route internet traffic to your AWS services.

---

## 📋 Table of Contents
- [Hosted Zones](#hosted-zones)
- [DNS Records](#dns-records)
- [Health Checks](#health-checks)

---

## 🔤 DNS Record Types Quick Reference
| Record Type | Purpose | Example Use |
|-------------|---------|-------------|
| **A** | Domain → IPv4 address | `example.com → 1.2.3.4` |
| **AAAA** | Domain → IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Domain → another domain | `www.example.com → example.com` |
| **Alias** | AWS-specific — Domain → AWS resource | `example.com → my-alb.amazonaws.com` |
| **MX** | Mail server routing | For email delivery |
| **TXT** | Text metadata | Domain verification, SPF records |
| **NS** | Name servers for the zone | Auto-created by Route 53 |

> ⚠️ **CNAME vs Alias:** Use **Alias** records (not CNAME) for AWS resources like ALB, CloudFront, S3. Alias records are free, faster, and work at the zone apex (e.g., `example.com` directly).

---

## Hosted Zones

```bash
# Create a public hosted zone for your domain
# A hosted zone is a container for all DNS records for your domain
# --caller-reference: a unique string to prevent duplicate zone creation
aws route53 create-hosted-zone \
  --name example.com \
  --caller-reference "$(date +%s)"

# After creating, copy the 4 NS (Name Server) records shown in the output
# Go to your domain registrar and set these as your domain's nameservers!

# List all hosted zones in your account
aws route53 list-hosted-zones

# Get details of a specific hosted zone (ID, name servers, record count)
aws route53 get-hosted-zone --id <hosted-zone-id>

# Delete a hosted zone (must delete all records first except default NS and SOA)
aws route53 delete-hosted-zone --id <hosted-zone-id>
```

---

## DNS Records

```bash
# Create an A record — maps your domain to an IPv4 address
# --ttl 300: DNS cache time in seconds (300 = 5 minutes, lower = faster changes)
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

# Create a CNAME record — maps a subdomain to another domain name
# Use for external services like Heroku, Vercel, etc.
# Note: CNAME cannot be used at the root domain (example.com) — use Alias instead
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

# Create an Alias A record — points your ROOT domain to an AWS service (free!)
# This is the CORRECT way to point example.com (not www) to an ALB or CloudFront
# HostedZoneId below is the zone ID of the ALB (not your own zone) — varies by region
aws route53 change-resource-record-sets \
  --hosted-zone-id <your-hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "myapp.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        }
      }
    }]
  }'

# Create a TXT record (for domain verification or SPF email records)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "example.com",
        "Type": "TXT",
        "TTL": 300,
        "ResourceRecords": [{"Value": "\"v=spf1 include:amazonses.com ~all\""}]
      }
    }]
  }'

# UPDATE an existing record (use UPSERT — creates if not exists, updates if exists)
aws route53 change-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "5.6.7.8"}]
      }
    }]
  }'

# DELETE a DNS record (you must provide the exact same TTL and value as when created)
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

# List ALL DNS records in a hosted zone
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id>

# List records as a readable table
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id> \
  --output table
```

---

## Health Checks

```bash
# Create an HTTP health check (Route 53 pings this endpoint regularly)
# If it fails, Route 53 can stop routing traffic to that server
# --request-interval 30: check every 30 seconds
# --failure-threshold 3: mark unhealthy after 3 consecutive failures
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

# Create an HTTPS health check
aws route53 create-health-check \
  --caller-reference "$(date +%s)" \
  --health-check-config '{
    "Port": 443,
    "Type": "HTTPS",
    "ResourcePath": "/health",
    "FullyQualifiedDomainName": "www.example.com",
    "RequestInterval": 30,
    "FailureThreshold": 3
  }'

# List all health checks and their current status
aws route53 list-health-checks

# Get health check status (Healthy/Unhealthy) in real time
aws route53 get-health-check-status \
  --health-check-id <health-check-id>

# Delete a health check
aws route53 delete-health-check --health-check-id <health-check-id>
```

---

## 🔗 ALB Hosted Zone IDs by Region

When creating Alias records pointing to ALBs, use these hosted zone IDs:

| Region | ALB Hosted Zone ID |
|--------|-------------------|
| us-east-1 (N. Virginia) | Z35SXDOTRQ7X7K |
| us-east-2 (Ohio) | Z3AADJGX6KTTL2 |
| us-west-1 (N. California) | Z368ELLRRE2KJ0 |
| us-west-2 (Oregon) | Z1H1FL5HABSF5 |
| eu-west-1 (Ireland) | Z32O12XQLNTSW2 |
| ap-southeast-1 (Singapore) | Z1LMS91P8CMLE5 |
| ap-south-1 (Mumbai) | ZP97RAFLXTNZK |
