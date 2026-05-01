# 🐳 ECS — Elastic Container Service

> Run Docker containers on AWS without managing servers.

---

## 📋 Table of Contents
- [Clusters](#clusters)
- [Task Definitions](#task-definitions)
- [Services](#services)
- [Tasks (One-off)](#tasks-one-off)
- [ECR (Container Registry)](#ecr-container-registry)

---

## Clusters

```bash
# Create an ECS cluster (Fargate — serverless containers)
aws ecs create-cluster \
  --cluster-name <my-cluster> \
  --capacity-providers FARGATE FARGATE_SPOT

# List all clusters
aws ecs list-clusters

# Describe a cluster
aws ecs describe-clusters --clusters <my-cluster>

# Delete a cluster
aws ecs delete-cluster --cluster <my-cluster>
```

---

## Task Definitions

```bash
# Register a task definition (save as task-def.json first)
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

aws ecs register-task-definition --cli-input-json file://task-def.json

# List task definitions
aws ecs list-task-definitions

# Describe a task definition
aws ecs describe-task-definition --task-definition my-app

# Deregister (delete) a task definition revision
aws ecs deregister-task-definition --task-definition my-app:1
```

---

## Services

```bash
# Create a Fargate service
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

# Create service with load balancer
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

# Update a service (e.g., scale or deploy new image)
aws ecs update-service \
  --cluster <my-cluster> \
  --service <my-service> \
  --task-definition my-app:2 \
  --desired-count 3 \
  --force-new-deployment

# List services in a cluster
aws ecs list-services --cluster <my-cluster>

# Describe a service
aws ecs describe-services \
  --cluster <my-cluster> \
  --services <my-service>

# Delete a service (scale to 0 first)
aws ecs update-service --cluster <my-cluster> --service <my-service> --desired-count 0
aws ecs delete-service --cluster <my-cluster> --service <my-service>
```

---

## Tasks (One-off)

```bash
# Run a one-off task (Fargate)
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

# List running tasks
aws ecs list-tasks --cluster <my-cluster>

# Stop a task
aws ecs stop-task \
  --cluster <my-cluster> \
  --task <task-id>
```

---

## ECR (Container Registry)

```bash
# Create an ECR repository
aws ecr create-repository --repository-name <my-app>

# Login to ECR
aws ecr get-login-password --region <region> | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.<region>.amazonaws.com

# Tag and push a Docker image
docker tag my-app:latest <account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/my-app:latest

# List images in a repository
aws ecr list-images --repository-name <my-app>

# Delete an ECR repository
aws ecr delete-repository --repository-name <my-app> --force
```
