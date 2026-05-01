# 🔒 ACM — AWS Certificate Manager

> Create and manage free SSL/TLS certificates for your domains.

---

## 📋 Table of Contents
- [Request Certificates](#request-certificates)
- [Validate & Manage](#validate--manage)
- [Attach to Services](#attach-to-services)

---

## Request Certificates

```bash
# Request a FREE SSL certificate for your domain
# --validation-method DNS: adds a DNS record to prove you own the domain
# (Recommended — automatic renewal)
aws acm request-certificate \
  --domain-name example.com \
  --validation-method DNS \
  --subject-alternative-names www.example.com api.example.com

# Request a wildcard certificate (covers all subdomains: *.example.com)
# One cert covers blog.example.com, app.example.com, api.example.com, etc.
aws acm request-certificate \
  --domain-name "*.example.com" \
  --validation-method DNS \
  --subject-alternative-names example.com

# Request with email validation (AWS sends email to domain owner)
aws acm request-certificate \
  --domain-name example.com \
  --validation-method EMAIL
```

---

## Validate & Manage

```bash
# List all certificates and their status (PENDING_VALIDATION, ISSUED, EXPIRED)
aws acm list-certificates

# Get full details including the DNS record you need to add for validation
# Look for 'ResourceRecord' in DomainValidationOptions — add this to your DNS
aws acm describe-certificate \
  --certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id>

# Automatically add the validation DNS record to Route 53 (if you use Route 53)
aws acm describe-certificate \
  --certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id> \
  --query "Certificate.DomainValidationOptions[0].ResourceRecord"

# Wait until the certificate is fully validated and issued
aws acm wait certificate-validated \
  --certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id>

# Import your own existing certificate (e.g., from Let's Encrypt)
aws acm import-certificate \
  --certificate fileb://cert.pem \
  --private-key fileb://privkey.pem \
  --certificate-chain fileb://chain.pem

# Delete a certificate (must be detached from all services first)
aws acm delete-certificate \
  --certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id>
```

---

## Attach to Services

```bash
# Attach certificate to an ALB listener (HTTPS on port 443)
aws elbv2 add-listener-certificates \
  --listener-arn <listener-arn> \
  --certificates CertificateArn=arn:aws:acm:<region>:<account-id>:certificate/<cert-id>

# Attach to CloudFront distribution (must be in us-east-1!)
# Done via the CloudFront update-distribution command — specify in DistributionConfig
# "ViewerCertificate": {
#   "ACMCertificateArn": "arn:aws:acm:us-east-1:<account-id>:certificate/<cert-id>",
#   "SSLSupportMethod": "sni-only"
# }

# List which resources a certificate is attached to
aws acm describe-certificate \
  --certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id> \
  --query "Certificate.InUseBy"
```
