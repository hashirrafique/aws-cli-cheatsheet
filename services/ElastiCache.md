# 🔴 ElastiCache — In-Memory Caching (Redis & Memcached)

> Speed up your applications with blazing-fast in-memory caching.

---

## 📋 Table of Contents
- [Subnet Groups](#subnet-groups)
- [Redis Cluster](#redis-cluster)
- [Memcached Cluster](#memcached-cluster)
- [Describe & Manage](#describe--manage)
- [Connect to Redis](#connect-to-redis)

---

## Subnet Groups

```bash
# Create a subnet group — tells ElastiCache which subnets to use
# Use private subnets for security (cache should not be publicly accessible)
aws elasticache create-cache-subnet-group \
  --cache-subnet-group-name <my-cache-subnet-group> \
  --cache-subnet-group-description "Cache Subnet Group" \
  --subnet-ids <subnet-id-1> <subnet-id-2>

# List all cache subnet groups
aws elasticache describe-cache-subnet-groups
```

---

## Redis Cluster

```bash
# Create a Redis cache cluster (single node — cheapest option)
# --cache-node-type cache.t3.micro: Free Tier eligible, 0.5 GB memory
# --engine redis: use Redis as the caching engine
# --num-cache-nodes 1: single node (no replication)
aws elasticache create-cache-cluster \
  --cache-cluster-id <my-redis> \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --engine-version 7.0 \
  --num-cache-nodes 1 \
  --cache-subnet-group-name <my-cache-subnet-group> \
  --security-group-ids <sg-id>

# Create a Redis Replication Group (primary + read replicas for HA)
# --automatic-failover-enabled: auto-promotes a replica if primary fails
# --num-cache-clusters 2: 1 primary + 1 replica
aws elasticache create-replication-group \
  --replication-group-id <my-redis-rg> \
  --replication-group-description "Redis Replication Group" \
  --cache-node-type cache.t3.micro \
  --engine redis \
  --engine-version 7.0 \
  --num-cache-clusters 2 \
  --automatic-failover-enabled \
  --cache-subnet-group-name <my-cache-subnet-group> \
  --security-group-ids <sg-id>
```

---

## Memcached Cluster

```bash
# Create a Memcached cluster (good for simple key-value caching)
# --num-cache-nodes 2: run 2 Memcached nodes for distributed caching
aws elasticache create-cache-cluster \
  --cache-cluster-id <my-memcached> \
  --cache-node-type cache.t3.micro \
  --engine memcached \
  --engine-version 1.6.17 \
  --num-cache-nodes 2 \
  --cache-subnet-group-name <my-cache-subnet-group>
```

---

## Describe & Manage

```bash
# List all cache clusters (Redis and Memcached)
aws elasticache describe-cache-clusters

# Get connection endpoint and status of a cluster
aws elasticache describe-cache-clusters \
  --cache-cluster-id <my-redis> \
  --show-cache-node-info

# List Redis replication groups
aws elasticache describe-replication-groups

# Modify cluster — change node type (requires replacement)
aws elasticache modify-cache-cluster \
  --cache-cluster-id <my-redis> \
  --cache-node-type cache.t3.small \
  --apply-immediately

# Delete a cache cluster
aws elasticache delete-cache-cluster \
  --cache-cluster-id <my-redis>

# Delete a replication group
aws elasticache delete-replication-group \
  --replication-group-id <my-redis-rg>
```

---

## Connect to Redis

```bash
# Get the Redis endpoint address
aws elasticache describe-cache-clusters \
  --cache-cluster-id <my-redis> \
  --show-cache-node-info \
  --query "CacheClusters[0].CacheNodes[0].Endpoint.Address" \
  --output text

# Connect using redis-cli (run from EC2 in same VPC)
redis-cli -h <endpoint> -p 6379

# Test connection with a PING (should return PONG)
redis-cli -h <endpoint> ping

# Set and Get a key (basic test)
redis-cli -h <endpoint> set mykey "Hello Redis"
redis-cli -h <endpoint> get mykey
```
