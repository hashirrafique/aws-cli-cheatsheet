# 🐳 ECS — Elastic Container Service

> Run Docker containers on AWS without managing servers. Use Fargate for fully serverless containers.

---

## 📋 Table of Contents
- [Clusters](#clusters)
- [Task Definitions](#task-definitions)
- [Services](#services)
- [Tasks (One-off)](#tasks-one-off)
- [ECR — Container Registry](#ecr--container-registry)

---

## 🔄 ECS Concepts at a Glance
| Concept | What it is |
|---------|-----------|
| **Cluster** | A logical grouping of services/tasks |
| **Task Definition** | The blueprint (what image, CPU, memory, ports) |
| **Service** | Keeps N copies of a task running continuously |
| **Task** | A single running instance of a task definition |
| **ECR** | AWS's private Docker image registry |

---

## Clusters

```bash
# Create an ECS cluster that can run Fargate (serverless) containers
# FARGATE: AWS manages the servers — you just pay for CPU/memory you use
# FARGATE_SPOT: same but uses spare capacity at up to 70% discount (can be interrupted)
aws ecs create-cluster \
  --cluster-name <my-cluster> \
  --capacity-providers FARGATE FARGATE_SPOT

# List all ECS clusters in your account
aws ecs list-clusters

# Get detailed information about a cluster (registered containers, status, etc.)
aws ecs describe-clusters --clusters <my-cluster>

# Delete a cluster (must stop/delete all services and tasks inside first)
aws ecs delete-cluster --cluster <my-cluster>
```

---

## Task Definitions

```bash
# Step 1: Create a task definition JSON file
# This is the blueprint for your container — what image to run, resources, ports, logs
cat > task-def.json << 'EOF'
{
  "family": "my-app",
  "networkMode": "awsvpc",
  "requiresCompatibilities": ["FARGATE"],
  "cpu": "256",
  "memory": "512",
  "executionRoleArn": "arn:aws:iam::<account-id>:role/ecsTaskExecutionRole",
  "containerDefinitions": [{
    "name": "my-container",
    "image": "<account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest",
    "portMappings": [{"containerPort": 80, "protocol": "tcp"}],
    "essential": true,
    "environment": [
      {"name": "NODE_ENV", "value": "production"}
    ],
    "logConfiguration": {
      "logDriver": "awslogs",
      "options": {
        "awslogs-group": "/ecs/my-app",
        "awslogs-region": "<region>",
        "awslogs-stream-prefix": "ecs"
      }
    }
  }]
}
EOF

# Step 2: Register the task definition with ECS
# Each registration creates a new revision (my-app:1, my-app:2, etc.)
aws ecs register-task-definition --cli-input-json file://task-def.json

# List all task definition families and their revisions
aws ecs list-task-definitions

# See full details of a specific task definition revision
aws ecs describe-task-definition --task-definition my-app

# Deregister (retire) a specific task definition revision
# Deregistered tasks can't be used for new deployments but old ones keep running
aws ecs deregister-task-definition --task-definition my-app:1
```

---

## Services

```bash
# Create a Fargate service that keeps 2 containers running at all times
# ECS will restart containers automatically if they crash
# --task-definition my-app:1: use revision 1 of the my-app task definition
# --desired-count 2: run exactly 2 containers at all times
# --network-configuration: which subnets/security groups the containers live in
aws ecs create-service \
  --cluster <my-cluster> \
  --service-name <my-service> \
  --task-definition my-app:1 \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets": ["<subnet-id-1>", "<subnet-id-2>"],
      "securityGroups": ["<sg-id>"],
      "assignPublicIp": "ENABLED"
    }
  }'

# Create service with a load balancer (recommended for production)
# Traffic from the ALB is forwarded to port 80 on the my-container container
aws ecs create-service \
  --cluster <my-cluster> \
  --service-name <my-service> \
  --task-definition my-app:1 \
  --desired-count 2 \
  --launch-type FARGATE \
  --load-balancers targetGroupArn=<target-group-arn>,containerName=my-container,containerPort=80 \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets": ["<subnet-id-1>"],
      "securityGroups": ["<sg-id>"],
      "assignPublicIp": "ENABLED"
    }
  }'

# Deploy a new version of the app (rolling update — no downtime)
# --force-new-deployment: pulls the latest image even if task definition didn't change
aws ecs update-service \
  --cluster <my-cluster> \
  --service <my-service> \
  --task-definition my-app:2 \
  --desired-count 3 \
  --force-new-deployment

# List all services running in a cluster
aws ecs list-services --cluster <my-cluster>

# Get detailed service status (running count, pending count, events)
aws ecs describe-services \
  --cluster <my-cluster> \
  --services <my-service>

# Delete a service — MUST scale to 0 first, then delete
aws ecs update-service --cluster <my-cluster> --service <my-service> --desired-count 0
aws ecs delete-service --cluster <my-cluster> --service <my-service>
```

---

## Tasks (One-off)

```bash
# Run a one-off task manually (e.g., a database migration, a batch job)
# Unlike a service, this runs once and stops — it's not restarted
aws ecs run-task \
  --cluster <my-cluster> \
  --task-definition my-app:1 \
  --launch-type FARGATE \
  --network-configuration '{
    "awsvpcConfiguration": {
      "subnets": ["<subnet-id>"],
      "securityGroups": ["<sg-id>"],
      "assignPublicIp": "ENABLED"
    }
  }'

# List all currently running tasks in a cluster
aws ecs list-tasks --cluster <my-cluster>

# List tasks for a specific service
aws ecs list-tasks \
  --cluster <my-cluster> \
  --service-name <my-service>

# Get task details (IP address, container status, started time)
aws ecs describe-tasks \
  --cluster <my-cluster> \
  --tasks <task-id>

# Forcefully stop a running task (ECS may restart it if it's part of a service)
aws ecs stop-task \
  --cluster <my-cluster> \
  --task <task-id>
```

---

## ECR — Container Registry

```bash
# Create a private Docker image repository on AWS
aws ecr create-repository --repository-name <my-app>

# Authenticate Docker to push/pull from your ECR registry
# This logs Docker in using your AWS credentials — valid for 12 hours
aws ecr get-login-password --region <region> | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.<region>.amazonaws.com

# Tag your local Docker image with the ECR repository URL
docker tag my-app:latest <account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest

# Push the image to ECR (must be logged in first)
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest

# Pull an image from ECR
docker pull <account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest

# List all images (tags) stored in a repository
aws ecr list-images --repository-name <my-app>

# Delete a specific image tag from ECR
aws ecr batch-delete-image \
  --repository-name <my-app> \
  --image-ids imageTag=old-v1.0

# Delete the entire ECR repository and all images inside
aws ecr delete-repository --repository-name <my-app> --force
```
