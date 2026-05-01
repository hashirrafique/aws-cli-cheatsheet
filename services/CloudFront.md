# 🚚 CloudFront — Content Delivery Network (CDN)

> Deliver your websites, APIs, images, and videos globally at low latency by caching content at 400+ edge locations worldwide.

---

## 📋 Table of Contents
- [Create Distributions](#create-distributions)
- [Invalidations (Clear Cache)](#invalidations-clear-cache)
- [View & Manage](#view--manage)

---

## 💡 How CloudFront Works
```
User (in Tokyo) → CloudFront Edge (Tokyo) → Cache Hit? Return Immediately
                                           → Cache Miss? Fetch from Origin (e.g., S3 in us-east-1)
```

**Benefits:** Faster load times globally + hides your origin + DDoS protection built-in

---

## Create Distributions

```bash
# Create a CloudFront distribution that serves files from an S3 bucket
# CloudFront caches your S3 files at edge locations worldwide
# --CallerReference: unique ID to prevent duplicate distributions
# ViewerProtocolPolicy: redirect-to-https forces HTTPS for all visitors
# CachePolicyId below is the "CachingOptimized" managed policy (best for S3)
aws cloudfront create-distribution \
  --distribution-config '{
    "CallerReference": "s3-dist-'$(date +%s)'",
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
    "Comment": "S3 static website CDN",
    "Enabled": true,
    "DefaultRootObject": "index.html"
  }'

# Create a CloudFront distribution in front of an ALB or API Gateway
# This adds a CDN cache + HTTPS + WAF capability in front of your backend
# CachePolicyId below is "CachingDisabled" — for dynamic API responses
# AllowedMethods includes PUT/POST/DELETE for full API support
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
```

---

## Invalidations (Clear Cache)

> When you update files in S3 or your backend, CloudFront may still serve old cached versions. Invalidations tell CloudFront to delete its cache and fetch fresh content.

```bash
# Clear the ENTIRE cache — forces CloudFront to re-fetch everything from origin
# /* means: invalidate all files (the * is a wildcard)
# ⚠️ First 1000 paths per month are free, then $0.005 per path
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"

# Invalidate only specific files (cheaper if you know exactly what changed)
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/index.html" "/about.html"

# Invalidate an entire folder (all files starting with /assets/)
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/assets/*"

# Check the status of an invalidation (takes 1-5 minutes to complete)
# Status will be: InProgress → Completed
aws cloudfront list-invalidations \
  --distribution-id <distribution-id>
```

---

## View & Manage

```bash
# List all CloudFront distributions with their IDs and domain names
aws cloudfront list-distributions

# Get a nicely formatted list of distributions
aws cloudfront list-distributions \
  --query "DistributionList.Items[*].[Id,DomainName,Origins.Items[0].DomainName,Status]" \
  --output table

# Get your CloudFront domain name (e.g., d111111abcdef8.cloudfront.net)
# This is the URL you share with users or point your custom domain to
aws cloudfront list-distributions \
  --query "DistributionList.Items[?Id=='<distribution-id>'].DomainName" \
  --output text

# Get full details of a distribution (cache behaviors, origins, etc.)
aws cloudfront get-distribution --id <distribution-id>

# ── To Delete a Distribution ─────────────────────────────────────────────
# Step 1: Get the current config + ETag (ETag is like a version lock)
aws cloudfront get-distribution-config --id <distribution-id>

# Step 2: Create a modified config file with "Enabled": false, then update it
aws cloudfront update-distribution \
  --id <distribution-id> \
  --if-match <ETag-from-above> \
  --distribution-config file://disabled-config.json

# Step 3: Wait for the distribution to be fully deployed (status: Deployed)
aws cloudfront wait distribution-deployed --id <distribution-id>

# Step 4: Now you can delete it
aws cloudfront delete-distribution \
  --id <distribution-id> \
  --if-match <ETag>
```

---

## 📊 CloudFront Managed Cache Policy IDs

| Policy Name | ID | Use Case |
|-------------|-----|----------|
| CachingOptimized | `658327ea-f89d-4fab-a63d-7e88639e58f6` | S3 static files |
| CachingDisabled | `4135ea2d-6df8-44a3-9df3-4b5a84be39ad` | Dynamic APIs |
| CachingOptimizedForUncompressedObjects | `b2884449-e4de-46a7-ac36-70bc7f1ddd6d` | Already compressed files |
