# 📊 CloudWatch — Monitoring & Logs

> Monitor AWS resources, create alarms, and analyze logs.

---

## 📋 Table of Contents
- [Logs](#logs)
- [Metrics](#metrics)
- [Alarms](#alarms)
- [Dashboards](#dashboards)

---

## Logs

```bash
# List all CloudWatch log groups (each service creates its own group)
aws logs describe-log-groups

# Create a custom log group for your application
aws logs create-log-group --log-group-name /my-app/logs

# List all log streams inside a log group (each Lambda invocation = one stream)
aws logs describe-log-streams \
  --log-group-name /aws/lambda/<my-function>

# View log events (messages) from the last 1 hour
# --start-time: Unix timestamp in milliseconds (multiply seconds by 1000)
aws logs filter-log-events \
  --log-group-name /aws/lambda/<my-function> \
  --start-time $(date -v-1H +%s000)

# Continuously stream/tail new logs in real-time (like 'tail -f' on Linux)
# Requires AWS CLI v2
aws logs tail /aws/lambda/<my-function> --follow

# Delete a log group and all its data (cannot be undone)
aws logs delete-log-group --log-group-name /my-app/logs
```

---

## Metrics

```bash
# Get CPU utilization data points for an EC2 instance over the last hour
# --period 300: group data into 5-minute (300 second) buckets
# --statistics Average: calculate the average within each bucket
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=<instance-id> \
  --start-time $(date -u -v-1H +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average

# List all available metric names for EC2 (CPU, network, disk, etc.)
aws cloudwatch list-metrics --namespace AWS/EC2

# List all available metric names for S3
aws cloudwatch list-metrics --namespace AWS/S3
```

---

## Alarms

```bash
# Create an alarm that fires when EC2 CPU stays above 80% for 10 minutes
# --period 300: check every 5 minutes
# --evaluation-periods 2: must breach threshold for 2 consecutive periods
# --alarm-actions: send notification to an SNS topic when alarm triggers
aws cloudwatch put-metric-alarm \
  --alarm-name "HighCPU-<instance-id>" \
  --alarm-description "CPU usage above 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=<instance-id> \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 2 \
  --alarm-actions arn:aws:sns:<region>:<account-id>:<sns-topic>

# List all alarms and their current state (OK, ALARM, INSUFFICIENT_DATA)
aws cloudwatch describe-alarms

# Show only alarms currently in the ALARM (triggered) state
aws cloudwatch describe-alarms --state-value ALARM

# Delete a specific alarm
aws cloudwatch delete-alarms --alarm-names "HighCPU-<instance-id>"
```

---

## Dashboards

```bash
# Create a visual dashboard with metrics and graphs
# dashboard.json contains the widget configuration
aws cloudwatch put-dashboard \
  --dashboard-name MyDashboard \
  --dashboard-body file://dashboard.json

# List all dashboards in your account
aws cloudwatch list-dashboards

# Delete a dashboard
aws cloudwatch delete-dashboards --dashboard-names MyDashboard
```
