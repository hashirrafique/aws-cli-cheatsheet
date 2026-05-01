# 🚚 CloudFront — Content Delivery Network (CDN)

> Deliver websites, APIs, and media globally with low latency.

---

## 📋 Table of Contents
- [Distributions](#distributions)
- [Invalidations (Cache Clear)](#invalidations-cache-clear)
- [Origins & Behaviors](#origins--behaviors)

---

## Distributions

```bash
# Create a CloudFront distribution from an S3 bucket
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "my-dist-'$(date +%s)'",
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "S3Origin",
        "DomainName": "<my-bucket-name>.s3.amazonaws.com",
        "S3OriginConfig": {"OriginAccessIdentity": ""}
      }]
    },
    "DefaultCacheBehavior": {
      "TargetOriginId": "S3Origin",
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
      "AllowedMethods": {
        "Quantity": 2,
        "Items": ["GET", "HEAD"]
      }
    },
    "Comment": "My CloudFront distribution",
    "Enabled": true,
    "DefaultRootObject": "index.html"
  }'

# Create from an ALB / API Gateway origin
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "api-dist-'$(date +%s)'",
    "Origins": {
      "Quantity": 1,
      "Items": [{
        "Id": "ALBOrigin",
        "DomainName": "<alb-dns-name>",
        "CustomOriginConfig": {
          "HTTPPort": 80,
          "HTTPSPort": 443,
          "OriginProtocolPolicy": "https-only"
        }
      }]
    },
    "DefaultCacheBehavior": {
      "TargetOriginId": "ALBOrigin",
      "ViewerProtocolPolicy": "redirect-to-https",
      "CachePolicyId": "4135ea2d-6df8-44a3-9df3-4b5a84be39ad",
      "AllowedMethods": {
        "Quantity": 7,
        "Items": ["GET","HEAD","OPTIONS","PUT","POST","PATCH","DELETE"]
      }
    },
    "Comment": "API CloudFront distribution",
    "Enabled": true
  }'

# List all distributions
aws cloudfront list-distributions

# Get a distribution by ID
aws cloudfront get-distribution --id <distribution-id>

# Disable a distribution (required before deletion)
# (Retrieve ETag first, then update)
ETAG=$(aws cloudfront get-distribution --id <distribution-id> --query ETag --output text)
CONFIG=$(aws cloudfront get-distribution --id <distribution-id> --query Distribution.DistributionConfig)
# Edit config to set "Enabled": false, then update:
aws cloudfront update-distribution \
  --id <distribution-id> \
  --if-match $ETAG \
  --distribution-config file://disabled-config.json

# Delete a distribution (must be disabled first)
aws cloudfront delete-distribution \
  --id <distribution-id> \
  --if-match $ETAG
```

---

## Invalidations (Cache Clear)

```bash
# Clear all cached files (invalidate everything)
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"

# Clear specific files
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/index.html" "/about.html" "/assets/*"

# Check invalidation status
aws cloudfront list-invalidations \
  --distribution-id <distribution-id>
```

---

## Origins & Behaviors

```bash
# List distributions with their domain names
aws cloudfront list-distributions \
  --query "DistributionList.Items[*].[Id,DomainName,Origins.Items[0].DomainName]" \
  --output table

# Get the CloudFront domain name for your distribution
aws cloudfront list-distributions \
  --query "DistributionList.Items[?Id=='<distribution-id>'].DomainName" \
  --output text
```
