# 🌱 Elastic Beanstalk — Easy App Deployment

> Deploy web applications without managing servers, load balancers, or auto scaling.

---

## 📋 Table of Contents
- [Applications](#applications)
- [Environments](#environments)
- [Deploy & Update](#deploy--update)
- [Manage & Monitor](#manage--monitor)

---

## Applications

```bash
# Create a Beanstalk application (top-level container for environments and versions)
aws elasticbeanstalk create-application \
  --application-name <my-app> \
  --description "My web application"

# List all Beanstalk applications
aws elasticbeanstalk describe-applications

# Create an application version from code in S3
# First, upload your application ZIP to S3, then register it as a version
aws elasticbeanstalk create-application-version \
  --application-name <my-app> \
  --version-label v1.0.0 \
  --source-bundle S3Bucket=<my-bucket>,S3Key=app-v1.zip \
  --description "Initial version"

# List all versions of an application
aws elasticbeanstalk describe-application-versions \
  --application-name <my-app>

# Delete an application (also deletes all environments and versions)
aws elasticbeanstalk delete-application \
  --application-name <my-app> \
  --terminate-env-by-force
```

---

## Environments

```bash
# Create a Web Server environment (handles HTTP traffic via a load balancer)
# --solution-stack-name: the platform (Node.js, Python, Java, PHP, Docker, etc.)
aws elasticbeanstalk create-environment \
  --application-name <my-app> \
  --environment-name <my-prod-env> \
  --solution-stack-name "64bit Amazon Linux 2 v5.8.0 running Node.js 18" \
  --version-label v1.0.0 \
  --option-settings \
    Namespace=aws:autoscaling:launchconfiguration,OptionName=InstanceType,Value=t2.micro

# Create a Worker environment (processes tasks from an SQS queue)
aws elasticbeanstalk create-environment \
  --application-name <my-app> \
  --environment-name <my-worker-env> \
  --solution-stack-name "64bit Amazon Linux 2 v5.8.0 running Node.js 18" \
  --tier Name=Worker,Type=SQS/HTTP,Version="1.0"

# List available platform solution stacks (to find the right platform name)
aws elasticbeanstalk list-available-solution-stacks \
  --query "SolutionStacks" \
  --output text | grep -i node

# List all environments
aws elasticbeanstalk describe-environments \
  --application-name <my-app>

# Get environment URL
aws elasticbeanstalk describe-environments \
  --environment-names <my-prod-env> \
  --query "Environments[0].CNAME" \
  --output text
```

---

## Deploy & Update

```bash
# Deploy a new version to an existing environment
# Beanstalk handles rolling update, health checks, and rollback
aws elasticbeanstalk update-environment \
  --environment-name <my-prod-env> \
  --version-label v2.0.0

# Create a new version AND deploy it in one step
aws elasticbeanstalk create-application-version \
  --application-name <my-app> \
  --version-label v2.0.0 \
  --source-bundle S3Bucket=<my-bucket>,S3Key=app-v2.zip

aws elasticbeanstalk update-environment \
  --environment-name <my-prod-env> \
  --version-label v2.0.0

# Swap URLs between two environments (blue/green zero-downtime deployment)
aws elasticbeanstalk swap-environment-cnames \
  --source-environment-name <my-staging-env> \
  --destination-environment-name <my-prod-env>

# Change environment settings (e.g., increase instance size)
aws elasticbeanstalk update-environment \
  --environment-name <my-prod-env> \
  --option-settings \
    Namespace=aws:autoscaling:launchconfiguration,OptionName=InstanceType,Value=t3.small
```

---

## Manage & Monitor

```bash
# Get the health status of an environment (Green/Yellow/Red)
aws elasticbeanstalk describe-environment-health \
  --environment-name <my-prod-env> \
  --attribute-names All

# View recent events and deployment logs
aws elasticbeanstalk describe-events \
  --environment-name <my-prod-env>

# Restart the web servers (without redeploying code)
aws elasticbeanstalk restart-app-server \
  --environment-name <my-prod-env>

# Rebuild the environment from scratch (useful if environment is corrupted)
aws elasticbeanstalk rebuild-environment \
  --environment-name <my-prod-env>

# Terminate (permanently delete) an environment
aws elasticbeanstalk terminate-environment \
  --environment-name <my-prod-env>
```
