# ⚖️ ELB — Elastic Load Balancer

> Distribute traffic across multiple EC2 instances or containers.

---

## 📋 Table of Contents
- [Application Load Balancer (ALB)](#application-load-balancer-alb)
- [Target Groups](#target-groups)
- [Listeners & Rules](#listeners--rules)
- [Describe & Delete](#describe--delete)

---

## Application Load Balancer (ALB)

```bash
# Create an Application Load Balancer
aws elbv2 create-load-balancer \
  --name <my-alb> \
  --subnets <subnet-id-1> <subnet-id-2> \
  --security-groups <sg-id> \
  --scheme internet-facing \
  --type application \
  --ip-address-type ipv4

# Create an internal (private) load balancer
aws elbv2 create-load-balancer \
  --name <my-internal-alb> \
  --subnets <subnet-id-1> <subnet-id-2> \
  --security-groups <sg-id> \
  --scheme internal \
  --type application

# List all load balancers
aws elbv2 describe-load-balancers

# Get load balancer DNS name
aws elbv2 describe-load-balancers \
  --names <my-alb> \
  --query "LoadBalancers[0].DNSName" \
  --output text
```

---

## Target Groups

```bash
# Create a target group (for EC2 instances)
aws elbv2 create-target-group \
  --name <my-targets> \
  --protocol HTTP \
  --port 80 \
  --vpc-id <vpc-id> \
  --health-check-path /health \
  --health-check-interval-seconds 30

# Register EC2 instances as targets
aws elbv2 register-targets \
  --target-group-arn arn:aws:elasticloadbalancing:<region>:<account-id>:targetgroup/<my-targets>/<id> \
  --targets Id=<instance-id-1> Id=<instance-id-2>

# Deregister targets
aws elbv2 deregister-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<instance-id>

# Check target health
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

# List all target groups
aws elbv2 describe-target-groups
```

---

## Listeners & Rules

```bash
# Create an HTTP listener (port 80)
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>

# Create an HTTPS listener (port 443) — requires SSL certificate
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTPS \
  --port 443 \
  --certificates CertificateArn=<acm-cert-arn> \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>

# Add a redirect rule (HTTP → HTTPS)
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'

# List listeners for a load balancer
aws elbv2 describe-listeners \
  --load-balancer-arn <alb-arn>
```

---

## Describe & Delete

```bash
# Delete a listener
aws elbv2 delete-listener --listener-arn <listener-arn>

# Delete a target group
aws elbv2 delete-target-group --target-group-arn <target-group-arn>

# Delete a load balancer
aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
```
