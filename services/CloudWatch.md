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
# List all log groups
aws logs describe-log-groups

# Create a log group
aws logs create-log-group --log-group-name /my-app/logs

# List log streams in a group
aws logs describe-log-streams \
  --log-group-name /aws/lambda/<my-function>

# View recent log events
aws logs filter-log-events \
  --log-group-name /aws/lambda/<my-function> \
  --start-time $(date -v-1H +%s000)

# Tail logs in real-time (requires aws-cli v2 + cloudwatch logs insights)
aws logs tail /aws/lambda/<my-function> --follow

# Delete a log group
aws logs delete-log-group --log-group-name /my-app/logs
```

---

## Metrics

```bash
# Get EC2 CPU utilization metric (last hour)
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=<instance-id> \
  --start-time $(date -u -v-1H +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Average

# List available metrics for EC2
aws cloudwatch list-metrics --namespace AWS/EC2

# List available metrics for S3
aws cloudwatch list-metrics --namespace AWS/S3
```

---

## Alarms

```bash
# Create a CPU alarm (alert when CPU > 80%)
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

# List all alarms
aws cloudwatch describe-alarms

# Get alarms in ALARM state
aws cloudwatch describe-alarms --state-value ALARM

# Delete an alarm
aws cloudwatch delete-alarms --alarm-names "HighCPU-<instance-id>"
```

---

## Dashboards

```bash
# Create a dashboard
aws cloudwatch put-dashboard \
  --dashboard-name MyDashboard \
  --dashboard-body file://dashboard.json

# List dashboards
aws cloudwatch list-dashboards

# Delete a dashboard
aws cloudwatch delete-dashboards --dashboard-names MyDashboard
```
