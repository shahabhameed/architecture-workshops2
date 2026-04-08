# Case 5: Pod Disruption Budgets & CNPG Failover — Deep Dive

## Overview

This case demonstrates the difference between running a PostgreSQL database as a single instance versus a properly configured CloudNativePG (CNPG) cluster with replicas, anti-affinity, and automatic failover.

**Pattern**: High Availability via redundancy + topology-aware scheduling
**Anti-pattern**: Single-instance stateful workload treated as "good enough"

## The Problem

A single CNPG instance has zero failover capacity:

```
┌─────────┐     ┌──────────────────────┐
│   API   │────►│  workshop-pg-1       │
│         │     │  (primary, only pod)  │
└─────────┘     └──────────────────────┘
                        Node-0

  Pod killed → 15–30s outage → pod restarts → recovery
```

When the primary is killed (node failure, maintenance drain, spot eviction), there is:
- **No replica to promote** — the only instance must restart from scratch
- **No read availability** — all queries fail during the outage
- **WAL replay required** — recovery time depends on how much WAL needs replaying
- **Risk of WAL corruption** — ungraceful termination can corrupt the checkpoint

## What CNPG Provides

CloudNativePG is a Kubernetes operator that manages PostgreSQL clusters natively. Key features used in this lab:

| Feature | What It Does |
|---------|-------------|
| **Instances** | Declarative replica count — operator handles streaming replication setup |
| **primaryUpdateStrategy** | `unsupervised` = automatic failover without human intervention |
| **enablePodAntiAffinity** | Ensures pods are scheduled on different nodes |
| **PodDisruptionBudget** | Auto-created by operator — prevents draining all instances simultaneously |
| **Service routing** | `-rw` service always points to current primary, `-ro` to replicas |

## The Fix

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: workshop-pg
spec:
  instances: 3                              # 1 primary + 2 replicas
  primaryUpdateStrategy: unsupervised       # Auto-failover
  affinity:
    enablePodAntiAffinity: true
    topologyKey: kubernetes.io/hostname     # Spread across nodes
```

After applying:

```
┌─────────┐     ┌───────────────┐  ┌───────────────┐  ┌───────────────┐
│   API   │────►│ workshop-pg-1 │  │ workshop-pg-2 │  │ workshop-pg-3 │
│         │     │ (primary)     │  │ (replica)     │  │ (replica)     │
└─────────┘     └───────────────┘  └───────────────┘  └───────────────┘
                    Node-0              Node-1              Node-2

  Primary killed → <1s promotion → replica becomes primary → writes continue
```

## How the Lab Works

### Architecture

```
  Driver (load generator)
    │
    │  HTTP writes @ 10 RPS for 60s
    ▼
  API Pod (/cases/pdb)
    │
    │  INSERT + SELECT via -rw service
    ▼
  CNPG Cluster (workshop-pg-rw:5432)
    │
    ├── workshop-pg-1 (primary)  ← killed at t=15s, t=25s, t=35s
    ├── workshop-pg-2 (replica)  ← promoted when primary dies
    └── workshop-pg-3 (replica)  ← promoted when pg-2 is killed
```

### Fault Injection

The driver's `FaultFunc` fires at t=15s and performs 3 pod deletions 10 seconds apart:

1. **t=15s**: Finds the current primary pod via label `role=primary`, deletes it with `--grace-period=5`
2. **t=25s**: Finds the new primary (promoted replica), deletes it
3. **t=35s**: Finds the new primary again, deletes it

With 3 instances, CNPG promotes a healthy replica each time. With 1 instance, each kill causes a full outage.

### What the Driver Measures

| Metric | Broken (1 instance) | Fixed (3 instances) |
|--------|-------------------|-------------------|
| Total requests | ~310 | ~600 |
| Error rate | ~16% | <5% |
| p95 latency | ~3,400ms | ~14ms |
| Score | ~57/100 | ~100/100 |

## Key Concepts

### Pod Disruption Budget (PDB)

CNPG automatically creates a PDB for the cluster. With 3 instances, the PDB allows 1 disruption at a time — meaning `kubectl drain` can evict 1 pod while the other 2 maintain quorum.

```bash
kubectl get pdb
# NAME          MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS
# workshop-pg   2               1                 1
```

### topologyKey: kubernetes.io/hostname

This tells the Kubernetes scheduler: "each unique value of this label is a separate failure domain." In our k3d cluster:

| Node | `kubernetes.io/hostname` value |
|------|-------------------------------|
| k3d-workshop-server-0 | `k3d-workshop-server-0` |
| k3d-workshop-agent-0 | `k3d-workshop-agent-0` |
| k3d-workshop-agent-1 | `k3d-workshop-agent-1` |

Anti-affinity ensures no two CNPG pods share the same hostname → each pod on a different node.

In production, you might use `topology.kubernetes.io/zone` to spread across availability zones.

### primaryUpdateStrategy: unsupervised

Controls what happens when the operator needs to restart the primary (e.g., PostgreSQL version upgrade, config change):

| Strategy | Behavior |
|----------|----------|
| `supervised` (default) | Operator waits for manual `cnpg promote` command |
| `unsupervised` | Operator automatically promotes a replica and restarts the old primary |

For the workshop, `unsupervised` ensures automatic failover without human intervention.

### CNPG Service Routing

CNPG creates Kubernetes services that track the current primary:

| Service | Routes To | Use For |
|---------|-----------|---------|
| `workshop-pg-rw` | Current primary | Writes (INSERT/UPDATE/DELETE) |
| `workshop-pg-ro` | Healthy replicas | Read-only queries |
| `workshop-pg-r` | Any healthy instance | Reads that tolerate slight lag |

The API pod connects to `-rw`, so writes automatically route to whoever is primary — even after a failover.

## Exploring Further

### Useful Commands

```bash
# CNPG cluster status
kubectl get cluster workshop-pg

# Which pod is primary
kubectl get pods -l cnpg.io/cluster=workshop-pg,role=primary

# Pod distribution across nodes
kubectl get pods -l cnpg.io/cluster=workshop-pg -o wide

# PDB status
kubectl get pdb

# CNPG connection string
kubectl get secret workshop-pg-app -o jsonpath='{.data.uri}' | base64 -d

# Watch failover in real-time (run in separate terminal during scenario)
kubectl get pods -l cnpg.io/cluster=workshop-pg -w
```

### What Happens During Failover

1. Primary pod is deleted
2. CNPG operator detects the primary is gone (via pod watch)
3. Operator selects the replica with the least replication lag
4. Operator promotes that replica to primary (`pg_promote()`)
5. `-rw` service endpoint is updated to point to the new primary
6. Old primary's pod is recreated as a new replica
7. New replica catches up via streaming replication

Total time: typically **<1 second** for the promotion, **2–5 seconds** for the service endpoint update.

### Production Considerations

| Aspect | Lab Setup | Production |
|--------|-----------|------------|
| Instances | 3 | 3+ (odd number recommended) |
| Anti-affinity | `kubernetes.io/hostname` | `topology.kubernetes.io/zone` |
| Sync replication | Default (async) | `synchronous.method: any, number: 1` for zero data loss |
| Backup | None | Continuous WAL archiving to S3/GCS |
| Monitoring | Driver reports | Prometheus + CNPG metrics exporter |
| Storage | Local PVCs | EBS gp3 / persistent SSDs |

## Related Patterns

- **Case 1 (Timeouts)**: Connection timeouts to the database during failover
- **Case 2 (TX Scope)**: Long transactions block failover promotion
- **Case 3 (Bulkheads)**: Isolating database workloads (read vs write pools)
- **Circuit Breaker**: Fail fast during failover instead of queuing requests
- **Retry with Backoff**: Handle transient connection errors during promotion
