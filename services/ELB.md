# ⚖️ ELB — Elastic Load Balancer

> Automatically distribute incoming traffic across multiple EC2 instances, containers, or Lambda functions.

---

## 📋 Table of Contents
- [Application Load Balancer (ALB)](#application-load-balancer-alb)
- [Target Groups](#target-groups)
- [Listeners & Rules](#listeners--rules)
- [Path-Based Routing](#path-based-routing)
- [Delete Resources](#delete-resources)

---

## 🔄 Load Balancer Types
| Type | Use Case |
|------|----------|
| **ALB** (Application) | HTTP/HTTPS, path/host-based routing, most common |
| **NLB** (Network) | TCP/UDP, ultra-low latency, static IPs |
| **CLB** (Classic) | Legacy — use ALB instead |

---

## Application Load Balancer (ALB)

```bash
# Create an internet-facing ALB (accessible from the public internet)
# --subnets: must be in at least 2 different availability zones
# --scheme internet-facing: has a public DNS name, accessible from internet
# --type application: HTTP/HTTPS load balancer (Layer 7)
aws elbv2 create-load-balancer \
  --name <my-alb> \
  --subnets <subnet-id-1> <subnet-id-2> \
  --security-groups <sg-id> \
  --scheme internet-facing \
  --type application \
  --ip-address-type ipv4

# Create an internal (private) ALB — only accessible within your VPC
# Used for routing traffic between microservices inside your network
aws elbv2 create-load-balancer \
  --name <my-internal-alb> \
  --subnets <subnet-id-1> <subnet-id-2> \
  --security-groups <sg-id> \
  --scheme internal \
  --type application

# Create a Network Load Balancer (for TCP/UDP, ultra-low latency needs)
aws elbv2 create-load-balancer \
  --name <my-nlb> \
  --subnets <subnet-id-1> <subnet-id-2> \
  --scheme internet-facing \
  --type network

# List all load balancers (ALB and NLB) in your account
aws elbv2 describe-load-balancers

# Get the DNS name of a load balancer (this is the URL your users access)
aws elbv2 describe-load-balancers \
  --names <my-alb> \
  --query "LoadBalancers[0].DNSName" \
  --output text

# Wait until the load balancer is fully active and ready
aws elbv2 wait load-balancer-available \
  --load-balancer-arns <alb-arn>
```

---

## Target Groups

```bash
# Create a target group — defines the backend servers traffic will be sent to
# --protocol HTTP: the load balancer talks HTTP to your backend
# --health-check-path: the URL endpoint the ALB pings to check if backend is healthy
aws elbv2 create-target-group \
  --name <my-targets> \
  --protocol HTTP \
  --port 80 \
  --vpc-id <vpc-id> \
  --health-check-path /health \
  --health-check-interval-seconds 30 \
  --healthy-threshold-count 2 \
  --unhealthy-threshold-count 3

# Register EC2 instances as targets (the ALB will send traffic to these)
aws elbv2 register-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<instance-id-1> Id=<instance-id-2>

# Register an EC2 instance on a specific port (if you run multiple services)
aws elbv2 register-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<instance-id>,Port=8080

# Remove an instance from the target group (stops getting traffic)
aws elbv2 deregister-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<instance-id>

# Check the health of all registered targets (healthy/unhealthy/initial)
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

# List all target groups
aws elbv2 describe-target-groups
```

---

## Listeners & Rules

```bash
# Create an HTTP listener on port 80 — forwards all traffic to a target group
# The listener is like a "door" the ALB opens to receive traffic
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>

# Create an HTTPS listener on port 443 (requires an ACM SSL certificate)
# Users connect securely — ALB decrypts the HTTPS and forwards plain HTTP to backend
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTPS \
  --port 443 \
  --certificates CertificateArn=<acm-cert-arn> \
  --default-actions Type=forward,TargetGroupArn=<target-group-arn>

# Create an HTTP→HTTPS redirect (best practice: always force HTTPS)
# Anyone visiting http:// gets automatically redirected to https://
aws elbv2 create-listener \
  --load-balancer-arn <alb-arn> \
  --protocol HTTP \
  --port 80 \
  --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'

# List all listeners attached to a load balancer
aws elbv2 describe-listeners \
  --load-balancer-arn <alb-arn>
```

---

## Path-Based Routing

```bash
# Add a routing rule: send /api/* requests to a different target group
# Useful for microservices — one ALB routes to multiple backend services
aws elbv2 create-rule \
  --listener-arn <listener-arn> \
  --priority 10 \
  --conditions '[{
    "Field": "path-pattern",
    "Values": ["/api/*"]
  }]' \
  --actions '[{
    "Type": "forward",
    "TargetGroupArn": "<api-target-group-arn>"
  }]'

# Add host-based routing: route api.example.com to a different target group
aws elbv2 create-rule \
  --listener-arn <listener-arn> \
  --priority 20 \
  --conditions '[{
    "Field": "host-header",
    "Values": ["api.example.com"]
  }]' \
  --actions '[{
    "Type": "forward",
    "TargetGroupArn": "<api-target-group-arn>"
  }]'

# List all routing rules for a listener
aws elbv2 describe-rules --listener-arn <listener-arn>
```

---

## Delete Resources

```bash
# Delete a listener (do this before deleting the load balancer)
aws elbv2 delete-listener --listener-arn <listener-arn>

# Delete a target group (cannot delete if still attached to a listener)
aws elbv2 delete-target-group --target-group-arn <target-group-arn>

# Delete the entire load balancer (listeners are deleted automatically)
aws elbv2 delete-load-balancer --load-balancer-arn <alb-arn>
```
