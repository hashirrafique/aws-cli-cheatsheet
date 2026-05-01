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
# Create an IAM role that Lambda functions will "wear" to get permissions
# The trust policy says: "Lambda service is allowed to assume this role"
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

# Give the role permission to write logs to CloudWatch (basic logging)
# AWSLambdaBasicExecutionRole is a pre-built AWS managed policy
aws iam attach-role-policy \
  --role-name lambda-execution-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

---

## Create Function

```bash
# Step 1: Write your Lambda function code (Node.js example)
cat > index.js << 'EOF'
exports.handler = async (event) => {
  console.log('Event:', JSON.stringify(event));
  return {
    statusCode: 200,
    body: JSON.stringify({ message: 'Hello from Lambda!' })
  };
};
EOF

# Step 2: Package the code into a ZIP file (required by Lambda)
zip function.zip index.js

# Step 3: Create the Lambda function and upload the ZIP
# --runtime nodejs18.x: which language runtime to use
# --handler index.handler: filename.exportedFunctionName
# --role: the IAM role ARN the function will use (replace <account-id>)
aws lambda create-function \
  --function-name <my-function> \
  --runtime nodejs18.x \
  --handler index.handler \
  --zip-file fileb://function.zip \
  --role arn:aws:iam::<account-id>:role/lambda-execution-role

# Create a Python Lambda function (same steps, different runtime/handler)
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
# Invoke the function synchronously and wait for the result
# --payload: the JSON event data sent to your function
# response.json: the output is saved here
aws lambda invoke \
  --function-name <my-function> \
  --payload '{"key": "value"}' \
  response.json && cat response.json

# Invoke using a JSON event file instead of inline JSON
aws lambda invoke \
  --function-name <my-function> \
  --payload file://event.json \
  response.json

# Invoke asynchronously — fires the function and returns immediately
# --invocation-type Event: don't wait for result (fire-and-forget)
aws lambda invoke \
  --function-name <my-function> \
  --invocation-type Event \
  --payload '{}' \
  response.json

# List all Lambda functions in your account
aws lambda list-functions

# Get the full configuration of a function (runtime, memory, timeout, etc.)
aws lambda get-function --function-name <my-function>
```

---

## Update & Manage

```bash
# Deploy new code to an existing Lambda function
zip function.zip index.js
aws lambda update-function-code \
  --function-name <my-function> \
  --zip-file fileb://function.zip

# Change the timeout (max 900s = 15 min) and memory allocation (128–10240 MB)
aws lambda update-function-configuration \
  --function-name <my-function> \
  --timeout 30 \
  --memory-size 256

# Delete a Lambda function (cannot be undone)
aws lambda delete-function --function-name <my-function>

# View recent logs from CloudWatch for debugging
aws logs filter-log-events \
  --log-group-name /aws/lambda/<my-function> \
  --start-time $(date -d '1 hour ago' +%s000)
```

---

## Event Triggers

```bash
# Allow S3 to call (invoke) your Lambda function
# --statement-id: a unique name for this permission entry
aws lambda add-permission \
  --function-name <my-function> \
  --statement-id s3-trigger \
  --action lambda:InvokeFunction \
  --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::<my-bucket-name>

# Tell the S3 bucket to invoke Lambda whenever a new object is uploaded
aws s3api put-bucket-notification-configuration \
  --bucket <my-bucket-name> \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:<region>:<account-id>:function:<my-function>",
      "Events": ["s3:ObjectCreated:*"]
    }]
  }'

# Create a scheduled trigger (like a cron job) — runs every 5 minutes
aws events put-rule \
  --name my-schedule \
  --schedule-expression "rate(5 minutes)"

# Allow EventBridge (CloudWatch Events) to invoke the Lambda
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
# Set environment variables that your function code can read at runtime
# Access in Node.js: process.env.DB_HOST
# Access in Python: os.environ['DB_HOST']
aws lambda update-function-configuration \
  --function-name <my-function> \
  --environment Variables='{DB_HOST=localhost,DB_PORT=5432,ENV=production}'

# View all environment variables currently set on the function
aws lambda get-function-configuration \
  --function-name <my-function> \
  --query "Environment.Variables"
```

---

## Layers

```bash
# Package shared code/dependencies into a layer (reusable across functions)
zip layer.zip nodejs/
aws lambda publish-layer-version \
  --layer-name <my-layer> \
  --zip-file fileb://layer.zip \
  --compatible-runtimes nodejs18.x

# Add a layer to an existing function (the :1 at the end is the version number)
aws lambda update-function-configuration \
  --function-name <my-function> \
  --layers arn:aws:lambda:<region>:<account-id>:layer:<my-layer>:1
```
