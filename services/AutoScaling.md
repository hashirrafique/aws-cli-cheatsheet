# ⚙️ Auto Scaling — Automatically Scale EC2 Capacity

> Automatically add or remove EC2 instances based on demand.

---

## 📋 Table of Contents
- [Launch Templates](#launch-templates)
- [Auto Scaling Groups](#auto-scaling-groups)
- [Scaling Policies](#scaling-policies)
- [Scheduled Scaling](#scheduled-scaling)
- [Instance Management](#instance-management)

---

## Launch Templates

```bash
# Create a launch template — a blueprint for the EC2 instances to be launched
# Auto Scaling uses this template to know what type of instance to create
aws ec2 create-launch-template \
  --launch-template-name <my-launch-template> \
  --version-description "Version 1" \
  --launch-template-data '{
    "ImageId": "ami-0c02fb55956c7d316",
    "InstanceType": "t2.micro",
    "KeyName": "<my-key-pair>",
    "SecurityGroupIds": ["<sg-id>"],
    "UserData": ""
  }'

# List all launch templates
aws ec2 describe-launch-templates

# Create a new version of a launch template (e.g., update AMI)
aws ec2 create-launch-template-version \
  --launch-template-name <my-launch-template> \
  --source-version 1 \
  --launch-template-data '{"ImageId": "ami-newid123"}'

# Delete a launch template
aws ec2 delete-launch-template \
  --launch-template-name <my-launch-template>
```

---

## Auto Scaling Groups

```bash
# Create an Auto Scaling Group (ASG) using a launch template
# --min-size: never go below this number of instances
# --max-size: never exceed this number of instances
# --desired-capacity: start with this many instances
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name <my-asg> \
  --launch-template LaunchTemplateName=<my-launch-template>,Version='$Latest' \
  --min-size 1 \
  --max-size 5 \
  --desired-capacity 2 \
  --vpc-zone-identifier "<subnet-id-1>,<subnet-id-2>" \
  --health-check-type EC2 \
  --health-check-grace-period 300

# Create an ASG and attach it to an Application Load Balancer
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name <my-asg> \
  --launch-template LaunchTemplateName=<my-launch-template>,Version='$Latest' \
  --min-size 1 \
  --max-size 5 \
  --desired-capacity 2 \
  --vpc-zone-identifier "<subnet-id-1>,<subnet-id-2>" \
  --target-group-arns <target-group-arn>

# List all Auto Scaling Groups
aws autoscaling describe-auto-scaling-groups

# Get the current number of instances and their health status
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names <my-asg> \
  --query "AutoScalingGroups[0].Instances"

# Manually change the desired capacity (e.g., scale up to 4 instances)
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name <my-asg> \
  --desired-capacity 4

# Update ASG min/max/desired without recreation
aws autoscaling update-auto-scaling-group \
  --auto-scaling-group-name <my-asg> \
  --min-size 2 \
  --max-size 10 \
  --desired-capacity 3

# Delete an Auto Scaling Group (terminates all instances inside)
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name <my-asg> \
  --force-delete
```

---

## Scaling Policies

```bash
# Create a Target Tracking policy — auto-scales to keep CPU at ~50%
# ASG will add instances when CPU > 50% and remove when CPU drops
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name <my-asg> \
  --policy-name CPUTargetTracking \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ASGAverageCPUUtilization"
    },
    "TargetValue": 50.0,
    "ScaleInCooldown": 300,
    "ScaleOutCooldown": 60
  }'

# Create a simple step scaling policy (scale out when alarm fires)
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name <my-asg> \
  --policy-name ScaleOutPolicy \
  --policy-type SimpleScaling \
  --adjustment-type ChangeInCapacity \
  --scaling-adjustment 2 \
  --cooldown 300

# List all scaling policies for an ASG
aws autoscaling describe-policies \
  --auto-scaling-group-name <my-asg>
```

---

## Scheduled Scaling

```bash
# Scale up to 5 instances every weekday morning at 8 AM UTC
# --recurrence: uses cron format (minute hour day month weekday)
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name <my-asg> \
  --scheduled-action-name ScaleUpMorning \
  --recurrence "0 8 * * 1-5" \
  --desired-capacity 5 \
  --min-size 3

# Scale down to 1 instance every night at 8 PM UTC (cost saving)
aws autoscaling put-scheduled-update-group-action \
  --auto-scaling-group-name <my-asg> \
  --scheduled-action-name ScaleDownNight \
  --recurrence "0 20 * * *" \
  --desired-capacity 1 \
  --min-size 1

# List all scheduled actions
aws autoscaling describe-scheduled-actions \
  --auto-scaling-group-name <my-asg>
```

---

## Instance Management

```bash
# Terminate a specific instance and replace it with a new one
# --should-decrement-desired-capacity false: replace instead of just remove
aws autoscaling terminate-instance-in-auto-scaling-group \
  --instance-id <instance-id> \
  --no-should-decrement-desired-capacity

# Put an instance into standby mode (remove from load balancer but keep it)
aws autoscaling enter-standby \
  --auto-scaling-group-name <my-asg> \
  --instance-ids <instance-id> \
  --should-decrement-desired-capacity

# Return a standby instance back to service
aws autoscaling exit-standby \
  --auto-scaling-group-name <my-asg> \
  --instance-ids <instance-id>
```
