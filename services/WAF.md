# 🛡️ WAF — Web Application Firewall

> Protect your web applications from common attacks like SQL injection, XSS, and bots.

---

## 📋 Table of Contents
- [Web ACLs](#web-acls)
- [Rules & Rule Groups](#rules--rule-groups)
- [Associate with Resources](#associate-with-resources)
- [IP Sets](#ip-sets)

---

## Web ACLs

```bash
# Create a Web ACL — the main WAF container (defines rules + default action)
# --scope REGIONAL: protects ALB, API Gateway in a region
# --scope CLOUDFRONT: must be in us-east-1, protects CloudFront distributions
aws wafv2 create-web-acl \
  --name <my-waf> \
  --scope REGIONAL \
  --default-action Allow={} \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=MyWAF \
  --region <region>

# List all Web ACLs
aws wafv2 list-web-acls \
  --scope REGIONAL \
  --region <region>

# Get details of a Web ACL (rules, ARN, etc.)
aws wafv2 get-web-acl \
  --name <my-waf> \
  --scope REGIONAL \
  --id <web-acl-id> \
  --region <region>

# Delete a Web ACL
aws wafv2 delete-web-acl \
  --name <my-waf> \
  --scope REGIONAL \
  --id <web-acl-id> \
  --lock-token <lock-token> \
  --region <region>
```

---

## Rules & Rule Groups

```bash
# Add AWS Managed Rule Groups to a Web ACL
# AWSManagedRulesCommonRuleSet: blocks common web attack patterns (OWASP Top 10)
# AWSManagedRulesSQLiRuleSet: specifically blocks SQL injection attempts
# AWSManagedRulesBotControlRuleSet: detects and blocks bots

# Update Web ACL to add managed rules (requires lock token from get-web-acl)
aws wafv2 update-web-acl \
  --name <my-waf> \
  --scope REGIONAL \
  --id <web-acl-id> \
  --lock-token <lock-token> \
  --default-action Allow={} \
  --rules '[
    {
      "Name": "AWSManagedRulesCommonRuleSet",
      "Priority": 1,
      "OverrideAction": {"None": {}},
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "CommonRuleSet"
      },
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesCommonRuleSet"
        }
      }
    },
    {
      "Name": "BlockSQLInjection",
      "Priority": 2,
      "OverrideAction": {"None": {}},
      "VisibilityConfig": {
        "SampledRequestsEnabled": true,
        "CloudWatchMetricsEnabled": true,
        "MetricName": "SQLiRuleSet"
      },
      "Statement": {
        "ManagedRuleGroupStatement": {
          "VendorName": "AWS",
          "Name": "AWSManagedRulesSQLiRuleSet"
        }
      }
    }
  ]' \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=MyWAF \
  --region <region>
```

---

## Associate with Resources

```bash
# Attach a Web ACL to an Application Load Balancer
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:<region>:<account-id>:regional/webacl/<my-waf>/<id> \
  --resource-arn arn:aws:elasticloadbalancing:<region>:<account-id>:loadbalancer/app/<alb-name>/<id> \
  --region <region>

# Attach to an API Gateway
aws wafv2 associate-web-acl \
  --web-acl-arn arn:aws:wafv2:<region>:<account-id>:regional/webacl/<my-waf>/<id> \
  --resource-arn arn:aws:apigateway:<region>::/restapis/<api-id>/stages/prod \
  --region <region>

# Detach Web ACL from a resource
aws wafv2 disassociate-web-acl \
  --resource-arn <resource-arn> \
  --region <region>

# List all resources protected by a Web ACL
aws wafv2 list-resources-for-web-acl \
  --web-acl-arn <web-acl-arn> \
  --region <region>
```

---

## IP Sets

```bash
# Create an IP set to block or allow specific IP addresses
aws wafv2 create-ip-set \
  --name BlockedIPs \
  --scope REGIONAL \
  --ip-address-version IPV4 \
  --addresses "192.168.1.1/32" "10.0.0.0/8" \
  --visibility-config SampledRequestsEnabled=true,CloudWatchMetricsEnabled=true,MetricName=BlockedIPs \
  --region <region>

# List all IP sets
aws wafv2 list-ip-sets \
  --scope REGIONAL \
  --region <region>

# Update an IP set (add/remove IP addresses)
aws wafv2 update-ip-set \
  --name BlockedIPs \
  --scope REGIONAL \
  --id <ip-set-id> \
  --lock-token <lock-token> \
  --addresses "192.168.1.1/32" "203.0.113.0/24" \
  --region <region>
```
