# 🏗️ CloudFormation — Infrastructure as Code

> Define your entire AWS infrastructure in YAML/JSON templates and deploy it automatically.

---

## 📋 Table of Contents
- [Stacks](#stacks)
- [Stack Operations](#stack-operations)
- [Change Sets](#change-sets)
- [Stack Outputs & Exports](#stack-outputs--exports)
- [Drift Detection](#drift-detection)

---

## Stacks

```bash
# Create a stack from a local template file
# CloudFormation reads the template and creates all resources automatically
aws cloudformation create-stack \
  --stack-name <my-stack> \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_IAM

# Create a stack with parameter overrides
# Parameters are defined in your template, overridden here
aws cloudformation create-stack \
  --stack-name <my-stack> \
  --template-body file://template.yaml \
  --parameters \
    ParameterKey=InstanceType,ParameterValue=t2.micro \
    ParameterKey=KeyName,ParameterValue=my-key \
  --capabilities CAPABILITY_IAM

# Create a stack from a template stored in S3 (for large templates)
aws cloudformation create-stack \
  --stack-name <my-stack> \
  --template-url https://s3.amazonaws.com/<bucket>/template.yaml \
  --capabilities CAPABILITY_IAM

# Wait until the stack creation is fully complete
aws cloudformation wait stack-create-complete \
  --stack-name <my-stack>

# List all CloudFormation stacks and their status
aws cloudformation list-stacks \
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE
```

---

## Stack Operations

```bash
# Update an existing stack with a modified template
# CloudFormation figures out what changed and only updates those resources
aws cloudformation update-stack \
  --stack-name <my-stack> \
  --template-body file://updated-template.yaml \
  --capabilities CAPABILITY_IAM

# Wait until the stack update is fully complete
aws cloudformation wait stack-update-complete \
  --stack-name <my-stack>

# Describe the stack (status, outputs, parameters, events)
aws cloudformation describe-stacks --stack-name <my-stack>

# View event history (useful for debugging failed deployments)
aws cloudformation describe-stack-events \
  --stack-name <my-stack>

# List all resources created by a stack
aws cloudformation list-stack-resources \
  --stack-name <my-stack>

# Delete a stack and ALL resources it created
aws cloudformation delete-stack --stack-name <my-stack>

# Wait until deletion is complete
aws cloudformation wait stack-delete-complete \
  --stack-name <my-stack>
```

---

## Change Sets

```bash
# Create a change set — preview WHAT will change before applying
# Safe way to review updates before executing them
aws cloudformation create-change-set \
  --stack-name <my-stack> \
  --template-body file://updated-template.yaml \
  --change-set-name <my-preview> \
  --capabilities CAPABILITY_IAM

# View the list of changes that will be made (add/modify/remove resources)
aws cloudformation describe-change-set \
  --stack-name <my-stack> \
  --change-set-name <my-preview>

# Apply/execute the change set (actually makes the changes)
aws cloudformation execute-change-set \
  --stack-name <my-stack> \
  --change-set-name <my-preview>

# Discard the change set without applying it
aws cloudformation delete-change-set \
  --stack-name <my-stack> \
  --change-set-name <my-preview>
```

---

## Stack Outputs & Exports

```bash
# Get the outputs from a deployed stack (e.g., URL, ARN, endpoint)
aws cloudformation describe-stacks \
  --stack-name <my-stack> \
  --query "Stacks[0].Outputs"

# List all exported values from all stacks (cross-stack references)
aws cloudformation list-exports
```

---

## Drift Detection

```bash
# Check if resources have been manually changed outside of CloudFormation
# "Drift" means the actual resource differs from the template definition
aws cloudformation detect-stack-drift --stack-name <my-stack>

# Get drift detection results (shows which resources have drifted)
aws cloudformation describe-stack-resource-drifts \
  --stack-name <my-stack> \
  --stack-resource-drift-status-filters MODIFIED DELETED
```

---

## 📄 Sample Template (template.yaml)

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: 'Sample EC2 instance with security group'

Parameters:
  InstanceType:
    Type: String
    Default: t2.micro

Resources:
  MySecurityGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Allow HTTP traffic
      SecurityGroupIngress:
        - IpProtocol: tcp
          FromPort: 80
          ToPort: 80
          CidrIp: 0.0.0.0/0

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref InstanceType
      ImageId: ami-0c02fb55956c7d316
      SecurityGroups:
        - !Ref MySecurityGroup
      Tags:
        - Key: Name
          Value: MyServer

Outputs:
  InstanceId:
    Value: !Ref MyEC2Instance
    Description: The ID of the EC2 instance
```
