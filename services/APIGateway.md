# 🌉 API Gateway — REST & HTTP APIs

> Build, deploy, and manage APIs that trigger Lambda functions or forward to backends.

---

## 📋 Table of Contents
- [HTTP APIs (Simpler)](#http-apis-simpler)
- [REST APIs (Full Featured)](#rest-apis-full-featured)
- [Stages & Deployments](#stages--deployments)
- [Custom Domains](#custom-domains)

---

## HTTP APIs (Simpler)

```bash
# Create a simple HTTP API (cheaper and faster than REST API)
# Great for Lambda integrations and simple CRUD APIs
aws apigatewayv2 create-api \
  --name <my-http-api> \
  --protocol-type HTTP \
  --cors-configuration AllowOrigins="*",AllowMethods="GET,POST,PUT,DELETE"

# Create a Lambda integration — connect the API to a Lambda function
# --integration-type AWS_PROXY: Lambda receives the full HTTP request
aws apigatewayv2 create-integration \
  --api-id <api-id> \
  --integration-type AWS_PROXY \
  --integration-uri arn:aws:lambda:<region>:<account-id>:function:<my-function> \
  --payload-format-version 2.0

# Create a route — maps a URL path to the integration
# e.g., GET /users → Lambda function
aws apigatewayv2 create-route \
  --api-id <api-id> \
  --route-key "GET /users" \
  --target integrations/<integration-id>

# Create a default stage and deploy the API so it's live
# --auto-deploy: automatically deploys any future changes
aws apigatewayv2 create-stage \
  --api-id <api-id> \
  --stage-name prod \
  --auto-deploy

# List all HTTP/WebSocket APIs
aws apigatewayv2 get-apis

# Delete an HTTP API
aws apigatewayv2 delete-api --api-id <api-id>

# Your API URL will be: https://<api-id>.execute-api.<region>.amazonaws.com/prod
```

---

## REST APIs (Full Featured)

```bash
# Create a REST API (supports request validation, API keys, usage plans)
aws apigateway create-rest-api \
  --name <my-rest-api> \
  --description "My REST API" \
  --endpoint-configuration types=REGIONAL

# Get the root resource ID (every REST API has a root '/' resource)
aws apigateway get-resources \
  --rest-api-id <api-id>

# Create a child resource (e.g., /users) under the root resource
aws apigateway create-resource \
  --rest-api-id <api-id> \
  --parent-id <root-resource-id> \
  --path-part users

# Add a GET method to the /users resource (no auth required here)
aws apigateway put-method \
  --rest-api-id <api-id> \
  --resource-id <resource-id> \
  --http-method GET \
  --authorization-type NONE

# Connect the GET /users method to a Lambda function
aws apigateway put-integration \
  --rest-api-id <api-id> \
  --resource-id <resource-id> \
  --http-method GET \
  --type AWS_PROXY \
  --integration-http-method POST \
  --uri arn:aws:apigateway:<region>:lambda:path/2015-03-31/functions/arn:aws:lambda:<region>:<account-id>:function:<my-function>/invocations

# List all REST APIs
aws apigateway get-rest-apis

# Delete a REST API
aws apigateway delete-rest-api --rest-api-id <api-id>
```

---

## Stages & Deployments

```bash
# Deploy the REST API to make it accessible at a URL
# A deployment is a snapshot of your API configuration
aws apigateway create-deployment \
  --rest-api-id <api-id> \
  --stage-name prod \
  --description "Production deployment"

# List all deployments for an API
aws apigateway get-deployments --rest-api-id <api-id>

# List all stages (prod, staging, dev)
aws apigateway get-stages --rest-api-id <api-id>

# Enable CloudWatch logging for a stage (for debugging)
aws apigateway update-stage \
  --rest-api-id <api-id> \
  --stage-name prod \
  --patch-operations op=replace,path=/*/*/logging/loglevel,value=INFO
```

---

## Custom Domains

```bash
# Create a custom domain name for your API (e.g., api.mysite.com)
# --certificate-arn: SSL certificate from ACM (must be in us-east-1 for edge)
aws apigateway create-domain-name \
  --domain-name api.example.com \
  --regional-certificate-arn arn:aws:acm:<region>:<account-id>:certificate/<cert-id> \
  --endpoint-configuration types=REGIONAL

# Map the custom domain to a specific API and stage
aws apigateway create-base-path-mapping \
  --domain-name api.example.com \
  --rest-api-id <api-id> \
  --stage prod

# List all custom domain names
aws apigateway get-domain-names
```
