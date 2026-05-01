# 🚢 EKS — Elastic Kubernetes Service

> Run Kubernetes clusters on AWS without managing the control plane.

---

## 📋 Table of Contents
- [Clusters](#clusters)
- [Node Groups](#node-groups)
- [Kubectl Setup](#kubectl-setup)
- [Deployments & Services](#deployments--services)
- [Fargate Profiles](#fargate-profiles)

---

## Clusters

```bash
# Create an EKS cluster (this only creates the control plane, NOT worker nodes)
# --kubernetes-version: which Kubernetes version to run
# --role-arn: IAM role the cluster uses to manage AWS resources
aws eks create-cluster \
  --name <my-cluster> \
  --kubernetes-version 1.29 \
  --role-arn arn:aws:iam::<account-id>:role/EKSClusterRole \
  --resources-vpc-config subnetIds=<subnet-id-1>,<subnet-id-2>,securityGroupIds=<sg-id>

# Wait until the cluster is ACTIVE and ready (takes ~10-15 minutes)
aws eks wait cluster-active --name <my-cluster>

# List all EKS clusters in your account
aws eks list-clusters

# Get full details about a cluster (endpoint, status, version, etc.)
aws eks describe-cluster --name <my-cluster>

# Delete a cluster (must delete node groups first)
aws eks delete-cluster --name <my-cluster>
```

---

## Node Groups

```bash
# Create a managed node group (EC2 worker nodes) for the cluster
# --node-role: IAM role that EC2 nodes use to join the cluster
# --instance-types: which EC2 type to use for worker nodes
# --scaling-config: min/max/desired number of nodes
aws eks create-nodegroup \
  --cluster-name <my-cluster> \
  --nodegroup-name <my-nodes> \
  --node-role arn:aws:iam::<account-id>:role/EKSNodeRole \
  --subnets <subnet-id-1> <subnet-id-2> \
  --instance-types t3.medium \
  --scaling-config minSize=1,maxSize=3,desiredSize=2 \
  --ami-type AL2_x86_64

# List node groups in a cluster
aws eks list-nodegroups --cluster-name <my-cluster>

# Describe a node group (status, instance types, scaling config)
aws eks describe-nodegroup \
  --cluster-name <my-cluster> \
  --nodegroup-name <my-nodes>

# Scale the node group (change number of EC2 worker nodes)
aws eks update-nodegroup-config \
  --cluster-name <my-cluster> \
  --nodegroup-name <my-nodes> \
  --scaling-config minSize=1,maxSize=5,desiredSize=3

# Delete a node group
aws eks delete-nodegroup \
  --cluster-name <my-cluster> \
  --nodegroup-name <my-nodes>
```

---

## Kubectl Setup

```bash
# Configure kubectl to connect to your EKS cluster
# This updates ~/.kube/config with cluster credentials
aws eks update-kubeconfig \
  --region <region> \
  --name <my-cluster>

# Verify kubectl is connected and can see the cluster
kubectl get nodes

# See all pods running across all namespaces
kubectl get pods --all-namespaces

# Get cluster info (endpoint URLs)
kubectl cluster-info
```

---

## Deployments & Services

```bash
# Deploy an application from a YAML manifest file
kubectl apply -f deployment.yaml

# List all deployments in the default namespace
kubectl get deployments

# Scale a deployment to 3 replicas
kubectl scale deployment <my-app> --replicas=3

# Expose a deployment as a LoadBalancer (creates AWS ELB automatically)
kubectl expose deployment <my-app> \
  --type=LoadBalancer \
  --port=80 \
  --target-port=8080

# Get the external IP/URL of the LoadBalancer
kubectl get service <my-app>

# Delete a deployment
kubectl delete deployment <my-app>
```

---

## Fargate Profiles

```bash
# Create a Fargate profile — run pods serverlessly without managing EC2 nodes
# Pods in the specified namespace will run on Fargate automatically
aws eks create-fargate-profile \
  --cluster-name <my-cluster> \
  --fargate-profile-name <my-fargate-profile> \
  --pod-execution-role-arn arn:aws:iam::<account-id>:role/EKSFargateRole \
  --subnets <private-subnet-id-1> <private-subnet-id-2> \
  --selectors namespace=my-namespace

# List Fargate profiles
aws eks list-fargate-profiles --cluster-name <my-cluster>

# Delete Fargate profile
aws eks delete-fargate-profile \
  --cluster-name <my-cluster> \
  --fargate-profile-name <my-fargate-profile>
```
