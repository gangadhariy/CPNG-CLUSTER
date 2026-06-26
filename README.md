# CloudNativePG PostgreSQL HA Cluster on Kubernetes

This guide deploys:

- CloudNativePG operator
- PostgreSQL cluster with 3 instances
- Automatic streaming replication
- Primary/Replica services
- Persistent storage
- Backend application connection testing

Architecture:

```
             Backend
                |
                |
    postgres-cluster-rw Service
                |
                |
          Primary Pod
      postgres-cluster-1
                |
    Streaming Replication
      /                   \
     /                     \
postgres-cluster-2       postgres-cluster-3
Replica                 Replica
```

Read traffic:

```
Backend
|
postgres-cluster-ro
|
Replicas
```

---

# 1. Create namespaces

```bash
kubectl create namespace database

kubectl create namespace backend
```

---

# 2. Install CloudNativePG Operator

Install CNPG:

```bash
kubectl apply --server-side \
-f https://raw.githubusercontent.com/cloudnative-pg/cloudnative-pg/main/releases/cnpg-1.26.0.yaml
```

Verify:

```bash
kubectl get pods -n cnpg-system
```

Expected:

```
cnpg-controller-manager   Running
```

---

# 3. Create PostgreSQL password secret

Create user password:

```bash
kubectl create secret generic postgres-secret \
-n database \
--from-literal=username=appuser \
--from-literal=password=password123
```

Verify:

```bash
kubectl get secret -n database
```

---

# 4. Create PostgreSQL Cluster

Create:

```bash
nano postgres-cluster.yaml
```

Content:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: postgres-cluster
  namespace: database
spec:
  instances: 3
  imageName: ghcr.io/cloudnative-pg/postgresql:17
  storage:
    size: 5Gi
    storageClass: sts-local-sc
  bootstrap:
    initdb:
      database: appdb
      owner: appuser
      secret:
        name: postgres-secret
```

Apply:

```bash
kubectl apply -f postgres-cluster.yaml
```

---

# 5. Verify PostgreSQL pods

```bash
kubectl get pods -n database -w
```

Expected:

```
postgres-cluster-1     Running
postgres-cluster-2     Running
postgres-cluster-3     Running
```

---

# 6. Check Services

```bash
kubectl get svc -n database
```

Expected:

```
postgres-cluster-rw
postgres-cluster-ro
postgres-cluster-any
```

---

## Service explanation

## Read Write Service

**Endpoint:** `postgres-cluster-rw.database.svc.cluster.local`

Used by applications.

Points to: Primary only

Supports:
- INSERT
- UPDATE
- DELETE
- CREATE

---

## Read Only Service

**Endpoint:** `postgres-cluster-ro.database.svc.cluster.local`

Points to replicas.

Supports: SELECT

---

# 7. Check Primary and Replicas

Enter primary:

```bash
kubectl exec -it postgres-cluster-1 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Password: `password123`

Check:

```sql
select pg_is_in_recovery();
```

Primary output:

```
false
```

---

Replica check:

```bash
kubectl exec -it postgres-cluster-2 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Run:

```sql
select pg_is_in_recovery();
```

Output:

```
true
```

---

# 8. Create table

Connect primary:

```bash
kubectl exec -it postgres-cluster-1 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Create:

```sql
CREATE TABLE users(
id INT PRIMARY KEY,
name VARCHAR(100)
);
```

---

# 9. Test replication

Insert:

```sql
INSERT INTO users VALUES(1,'Gangadhar');
```

Check replica:

```bash
kubectl exec -it postgres-cluster-2 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Run:

```sql
select * from users;
```

Expected:

```
id | name
---+----------
1  | Gangadhar
```

Replication works.

---

# 10. Check replication status

On primary:

```sql
select
application_name,
state,
sync_state
from pg_stat_replication;
```

Expected:

```
postgres-cluster-2 streaming
postgres-cluster-3 streaming
```

---

# 11. Backend Deployment

Backend uses the service:

```bash
postgres-cluster-rw.database.svc.cluster.local
```

Environment variables:

```yaml
env:
  - name: DB_HOST
    value: postgres-cluster-rw.database.svc.cluster.local
  - name: DB_NAME
    value: appdb
  - name: DB_USER
    value: appuser
  - name: DB_PASSWORD
    value: password123
```

---

# 12. Test API

Expose backend:

```bash
kubectl get svc -n backend
```

Example output:

```
backend-service NodePort 32585
```

---

Create user (PUT request):

```bash
curl -X PUT http://NODE_IP:32585/users \
  -H "Content-Type: application/json" \
  -d '{
    "id": 2,
    "name": "TestUser"
  }'
```

---

Read users (GET request):

```bash
curl http://NODE_IP:32585/users
```

Output:

```json
[
 [1,"Gangadhar"],
 [2,"TestUser"]
]
```

---

# 13. Verify data from PostgreSQL

Primary:

```bash
kubectl exec -it postgres-cluster-1 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Run:

```sql
select * from users;
```

---

Replica:

```bash
kubectl exec -it postgres-cluster-2 \
-n database \
-- psql -h localhost -U appuser -d appdb
```

Run:

```sql
select * from users;
```

Both show same data.

---

# 14. Test Pod Failure

Delete primary:

```bash
kubectl delete pod postgres-cluster-1 -n database
```

Watch:

```bash
kubectl get pods -n database -w
```

CNPG will:

* detect failure
* promote replica
* recreate pod
* move rw service

Check:

```bash
kubectl get svc -n database
```

Backend continues using:

```
postgres-cluster-rw
```

No application change.

---

# 15. Important DNS

Normal Service DNS:

```
service.namespace.svc.cluster.local
```

Example:

```
postgres-cluster-rw.database.svc.cluster.local
```

---

Stateful Pod DNS:

```
pod.service.namespace.svc.cluster.local
```

Example:

```
postgres-cluster-1.postgres-cluster.database.svc.cluster.local
```

---

# Summary

CNPG provides:

* Stateful PostgreSQL pods
* Persistent volumes
* Automatic replication
* Automatic failover
* Primary service
* Replica service

Applications connect only to:

```bash
postgres-cluster-rw
```

Never directly to pod names:

```bash
postgres-cluster-1
postgres-cluster-2
postgres-cluster-3
```

Reason: Roles can change during failover.
