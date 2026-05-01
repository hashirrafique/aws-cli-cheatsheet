# ⚡ Lambda — Serverless Functions

> Create and deploy serverless functions that run without managing servers.

---

## 📋 Table of Contents
- [IAM Role for Lambda](#iam-role-for-lambda)
- [Create Function](#create-function)
- [Invoke & Test](#invoke--test)
- [Update & Manage](#update--manage)
- [Event Triggers](#event-triggers)
- [Environment Variables](#environment-variables)
- [Layers](#layers)

---

## IAM Role for Lambda

```bash
# Create an execution role for Lambda
aws iam create-role \
  --role-name lambda-execution-role \
  --assume-role-policy-document '{
    "Version": "2012-10-17",
    "Statement": [{
      "Effect": "Allow",
      "Principal": {"Service": "lambda.amazonaws.com"},
      "Action": "sts:AssumeRole"
    }]
  }'

# Attach basic Lambda execution policy
aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

---

## Create Function

```bash
# Step 1: Create your function code
cat > index.js << 'EOF'
exports.handler = async (event) => {
  console.log('Event:', JSON.stringify(event));
  return {
    statusCode: 200,
    body: JSON.stringify({ message: 'Hello from Lambda!' })
  };
};
EOF

# Step 2: Zip the code
zip function.zip index.js

# Step 3: Create the Lambda function (Node.js)
aws lambda create-function \
  --function-name <my-function> \
  --runtime nodejs18.x \
  --handler index.handler \
  --zip-file fileb://function.zip \
  --role arn:aws:iam::<account-id>:role/lambda-execution-role

# Create a Python Lambda function
zip function.zip lambda_function.py
aws lambda create-function \
  --function-name <my-python-function> \
  --runtime python3.11 \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://function.zip \
  --role arn:aws:iam::<account-id>:role/lambda-execution-role
```

---

## Invoke & Test

```bash
# Invoke a function synchronously
aws lambda invoke \
  --function-name <my-function> \
  --payload '{"key": "value"}' \
  response.json && cat response.json

# Invoke with an event file
aws lambda invoke \
  --function-name <my-function> \
  --payload file://event.json \
  response.json

# Invoke asynchronously (fire and forget)
aws lambda invoke \
  --function-name <my-function> \
  --invocation-type Event \
  --payload '{}' \
  response.json

# List all functions
aws lambda list-functions

# Get function configuration
aws lambda get-function --function-name <my-function>
```

---

## Update & Manage

```bash
# Update function code
zip function.zip index.js
aws lambda update-function-code \
  --function-name <my-function> \
  --zip-file fileb://function.zip

# Update timeout and memory
aws lambda update-function-configuration \
  --function-name <my-function> \
  --timeout 30 \
  --memory-size 256

# Delete a function
aws lambda delete-function --function-name <my-function>

# Get CloudWatch logs for a function
aws logs filter-log-events \
  --log-group-name /aws/lambda/<my-function> \
  --start-time $(date -d '1 hour ago' +%s000)
```

---

## Event Triggers

```bash
# Add S3 trigger (allow S3 to invoke Lambda)
aws lambda add-permission \
  --function-name <my-function> \
  --statement-id s3-trigger \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::<my-bucket-name>

# Create S3 bucket notification
aws s3api put-bucket-notification-configuration \
  --bucket <my-bucket-name> \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:<region>:<account-id>:function:<my-function>",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'

# Create a scheduled trigger (every 5 minutes)
aws events put-rule \
  --name my-schedule \
  --schedule-expression "rate(5 minutes)"

aws lambda add-permission \
  --function-name <my-function> \
  --statement-id scheduled-event \
  --action lambda:InvokeFunction \
  --principal events.amazonaws.com \
  --source-arn arn:aws:events:<region>:<account-id>:rule/my-schedule
```

---

## Environment Variables

```bash
# Set environment variables
aws lambda update-function-configuration \
  --function-name <my-function> \
  --environment Variables='{DB_HOST=localhost,DB_PORT=5432,ENV=production}'

# Get environment variables
aws lambda get-function-configuration \
  --function-name <my-function> \
  --query "Environment.Variables"
```

---

## Layers

```bash
# Publish a Lambda layer
zip layer.zip nodejs/
aws lambda publish-layer-version \
  --layer-name <my-layer> \
  --zip-file fileb://layer.zip \
  --compatible-runtimes nodejs18.x

# Attach a layer to a function
aws lambda update-function-configuration \
  --function-name <my-function> \
  --layers arn:aws:lambda:<region>:<account-id>:layer:<my-layer>:1
```
