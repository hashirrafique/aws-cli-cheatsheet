# 🏦 Redshift — Cloud Data Warehouse

> Analyze petabytes of data using SQL queries on a fully managed data warehouse.

---

## 📋 Table of Contents
- [Clusters](#clusters)
- [Connect & Query](#connect--query)
- [Snapshots](#snapshots)
- [Serverless](#serverless)

---

## Clusters

```bash
# Create a Redshift cluster (traditional, node-based)
# --node-type dc2.large: dense compute nodes optimized for fast queries
# --number-of-nodes 2: a multi-node cluster (1 leader + 1 compute)
# --master-username: the admin SQL user
aws redshift create-cluster \
  --cluster-identifier <my-redshift> \
  --node-type dc2.large \
  --number-of-nodes 2 \
  --master-username admin \
  --master-user-password <YourPassword123!> \
  --db-name analytics \
  --port 5439 \
  --publicly-accessible \
  --vpc-security-group-ids <sg-id>

# Create a single-node cluster (cheapest option for dev/testing)
aws redshift create-cluster \
  --cluster-identifier <my-redshift-dev> \
  --node-type dc2.large \
  --master-username admin \
  --master-user-password <YourPassword123!> \
  --db-name dev

# Wait until cluster is available (takes ~5–10 minutes)
aws redshift wait cluster-available \
  --cluster-identifier <my-redshift>

# List all clusters and their status
aws redshift describe-clusters

# Get the connection endpoint for a cluster
aws redshift describe-clusters \
  --cluster-identifier <my-redshift> \
  --query "Clusters[0].Endpoint.Address" \
  --output text

# Pause a cluster (stop charges but keep data — great for dev clusters overnight)
aws redshift pause-cluster \
  --cluster-identifier <my-redshift>

# Resume a paused cluster
aws redshift resume-cluster \
  --cluster-identifier <my-redshift>

# Resize a cluster (change number of nodes or node type)
aws redshift modify-cluster \
  --cluster-identifier <my-redshift> \
  --number-of-nodes 4

# Delete a cluster (saves a final snapshot by default)
aws redshift delete-cluster \
  --cluster-identifier <my-redshift> \
  --final-cluster-snapshot-identifier my-final-snapshot

# Delete without saving a snapshot
aws redshift delete-cluster \
  --cluster-identifier <my-redshift> \
  --skip-final-cluster-snapshot
```

---

## Connect & Query

```bash
# Connect to Redshift using psql (it's PostgreSQL-compatible)
psql -h <endpoint> -U admin -d analytics -p 5439

# Run a query directly from the CLI (no client needed)
aws redshift-data execute-statement \
  --cluster-identifier <my-redshift> \
  --database analytics \
  --db-user admin \
  --sql "SELECT COUNT(*) FROM my_table"

# Get the results of an executed query
aws redshift-data get-statement-result \
  --id <statement-id>

# Run a query and wait for results (synchronous)
aws redshift-data execute-statement \
  --cluster-identifier <my-redshift> \
  --database analytics \
  --db-user admin \
  --sql "CREATE TABLE events (id INT, event_name VARCHAR(100), created_at TIMESTAMP)"
```

---

## Snapshots

```bash
# Create a manual snapshot of the cluster (a full backup)
aws redshift create-cluster-snapshot \
  --cluster-identifier <my-redshift> \
  --snapshot-identifier <my-snapshot-$(date +%Y%m%d)>

# List all snapshots
aws redshift describe-cluster-snapshots \
  --cluster-identifier <my-redshift>

# Restore a cluster from a snapshot
aws redshift restore-from-cluster-snapshot \
  --cluster-identifier <restored-cluster> \
  --snapshot-identifier <my-snapshot>

# Delete a snapshot
aws redshift delete-cluster-snapshot \
  --snapshot-identifier <my-snapshot>
```

---

## Serverless

```bash
# Create a Redshift Serverless namespace (no cluster to manage!)
# Automatically scales capacity up/down based on query demand
aws redshift-serverless create-namespace \
  --namespace-name <my-namespace> \
  --admin-username admin \
  --admin-user-password <YourPassword123!> \
  --db-name analytics

# Create a workgroup (the compute layer for serverless)
aws redshift-serverless create-workgroup \
  --namespace-name <my-namespace> \
  --workgroup-name <my-workgroup> \
  --base-capacity 8

# List serverless workgroups
aws redshift-serverless list-workgroups

# Delete serverless workgroup and namespace
aws redshift-serverless delete-workgroup --workgroup-name <my-workgroup>
aws redshift-serverless delete-namespace --namespace-name <my-namespace>
```
