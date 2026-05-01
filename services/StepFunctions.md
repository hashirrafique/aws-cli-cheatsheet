# 🔁 Step Functions — Serverless Workflow Orchestration

> Coordinate multiple AWS services into visual, serverless workflows.

---

## 📋 Table of Contents
- [State Machines](#state-machines)
- [Executions](#executions)
- [Activities](#activities)

---

## State Machines

```bash
# Create a state machine from an Amazon States Language (ASL) definition
# A state machine is a visual workflow made of states (steps)
# Each state can invoke Lambda, wait, make choices, run parallel tasks, etc.
aws stepfunctions create-state-machine \
  --name <my-workflow> \
  --role-arn arn:aws:iam::<account-id>:role/StepFunctionsRole \
  --definition '{
    "Comment": "A simple order processing workflow",
    "StartAt": "ValidateOrder",
    "States": {
      "ValidateOrder": {
        "Type": "Task",
        "Resource": "arn:aws:lambda:<region>:<account-id>:function:ValidateOrder",
        "Next": "ProcessPayment"
      },
      "ProcessPayment": {
        "Type": "Task",
        "Resource": "arn:aws:lambda:<region>:<account-id>:function:ProcessPayment",
        "Next": "ShipOrder"
      },
      "ShipOrder": {
        "Type": "Task",
        "Resource": "arn:aws:lambda:<region>:<account-id>:function:ShipOrder",
        "End": true
      }
    }
  }'

# Create from a file (cleaner for complex workflows)
aws stepfunctions create-state-machine \
  --name <my-workflow> \
  --role-arn arn:aws:iam::<account-id>:role/StepFunctionsRole \
  --definition file://workflow.json

# List all state machines
aws stepfunctions list-state-machines

# Get the definition and metadata of a state machine
aws stepfunctions describe-state-machine \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow>

# Update a state machine with a new definition
aws stepfunctions update-state-machine \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow> \
  --definition file://updated-workflow.json

# Delete a state machine
aws stepfunctions delete-state-machine \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow>
```

---

## Executions

```bash
# Start running a workflow with input data
# The state machine receives this JSON as its initial input
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow> \
  --input '{"orderId": "ORD-12345", "amount": 99.99}'

# Give the execution a custom name (useful for tracking specific orders/events)
aws stepfunctions start-execution \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow> \
  --name "order-ORD-12345" \
  --input '{"orderId": "ORD-12345"}'

# List all executions for a state machine (running, succeeded, failed)
aws stepfunctions list-executions \
  --state-machine-arn arn:aws:states:<region>:<account-id>:stateMachine:<my-workflow>

# Get the status, input, and output of a specific execution
aws stepfunctions describe-execution \
  --execution-arn arn:aws:states:<region>:<account-id>:execution:<my-workflow>:<execution-name>

# See the step-by-step history of an execution (useful for debugging failures)
aws stepfunctions get-execution-history \
  --execution-arn arn:aws:states:<region>:<account-id>:execution:<my-workflow>:<execution-name>

# Stop a running execution (marks it as ABORTED)
aws stepfunctions stop-execution \
  --execution-arn arn:aws:states:<region>:<account-id>:execution:<my-workflow>:<execution-name> \
  --error "ManualStop" \
  --cause "Manually stopped by operator"
```

---

## Activities

```bash
# Create an activity — a task that a worker outside AWS can complete
# Used when you need a human approval step or an on-premise system to do work
aws stepfunctions create-activity \
  --name <human-approval-task>

# List all activities
aws stepfunctions list-activities

# Delete an activity
aws stepfunctions delete-activity \
  --activity-arn arn:aws:states:<region>:<account-id>:activity:<human-approval-task>
```
