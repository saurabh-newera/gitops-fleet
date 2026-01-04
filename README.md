# GitOps Fleet Configuration Repository

This repository contains the Fleet configuration for managing Helm chart deployments across multiple edge clusters using Rancher Fleet.

## Table of Contents

- [Philosophy](#philosophy)
- [Repository Structure](#repository-structure)
- [Architecture Overview](#architecture-overview)
- [How Fleet Works](#how-fleet-works)
- [Configuration Management](#configuration-management)
- [Release Management](#release-management)
- [Upgrade Process](#upgrade-process)
- [Adding a New Cluster](#adding-a-new-cluster)
- [Adding a New Release](#adding-a-new-release)
- [Troubleshooting](#troubleshooting)
- [Alternative Approaches](#alternative-approaches)

---

## Philosophy

### GitOps Principles

This repository follows GitOps principles where:

1. **Git is the single source of truth** - All configuration is stored in Git
2. **Declarative configuration** - We describe the desired state, not the steps to get there
3. **Changes via Pull Requests** - All changes go through code review
4. **Automated reconciliation** - Fleet continuously ensures actual state matches desired state

### Separation of Concerns

We maintain two separate repositories:

| Repository | Purpose | Contains |
|------------|---------|----------|
| `helm-charts` | **Code Repository** | Helm charts, application code, templates |
| `gitops-fleet` | **Configuration Repository** | Fleet config, cluster inventory, release definitions |

**Why separate?**
- Helm charts are versioned and released independently
- Cluster configuration changes more frequently than application code
- Different teams may manage infrastructure vs application
- Clear audit trail for configuration changes

### Release Train Model

We use a **version-based release train** model:

```
┌─────────────────────────────────────────────────────────────┐
│                     RELEASE TRAINS                          │
│                                                             │
│   v1.4.0 (Stable)          v1.5.0 (Pilot)                  │
│   ┌─────────────────┐      ┌─────────────────┐             │
│   │ saurabh-k8s     │      │ anakin-cluster-2│             │
│   │ anakin-cluster  │      │ (testing)       │             │
│   │ (production)    │      └─────────────────┘             │
│   └─────────────────┘                                       │
│                                                             │
│   Clusters are grouped by the release version they run.    │
│   Promotion = changing the release-version label.          │
└─────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
gitops-fleet/
│
├── README.md                 # This file
│
├── clusters/                 # Cluster inventory and configuration
│   ├── fleet.yaml           # Tells Fleet to apply these to management cluster
│   ├── saurabh-kubernetes-cluster.yaml
│   ├── anakin-cluster.yaml
│   └── anakin-cluster-2.yaml
│
└── releases/                 # Release definitions (GitRepo resources)
    ├── fleet.yaml           # Tells Fleet to apply these to management cluster
    ├── v1.4.0.yaml          # GitRepo for v1.4.0 clusters
    └── v1.5.0.yaml          # GitRepo for v1.5.0 clusters
```

### Directory Purposes

#### `clusters/`
Contains Cluster resource definitions that:
- Define which clusters exist in the fleet
- Assign labels for routing (which release version)
- Store cluster-specific configuration as labels (IPs, replicas, storage, etc.)

#### `releases/`
Contains GitRepo resource definitions that:
- Point to the helm-charts repository
- Define which clusters receive which version (via label selectors)
- Map cluster labels to Helm values

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                            GITOPS ARCHITECTURE                                │
│                                                                               │
│  ┌─────────────────┐         ┌─────────────────┐         ┌────────────────┐  │
│  │   gitops-fleet  │         │   helm-charts   │         │  Edge Clusters │  │
│  │   (Config)      │         │   (Code)        │         │                │  │
│  │                 │         │                 │         │  ┌──────────┐  │  │
│  │  clusters/      │         │  k8s/           │         │  │ saurabh  │  │  │
│  │  releases/      │         │    nginx/       │         │  │ -k8s     │  │  │
│  │                 │         │    redis/       │         │  └──────────┘  │  │
│  └────────┬────────┘         │    httpbin/     │         │  ┌──────────┐  │  │
│           │                  │    postgres/    │         │  │ anakin   │  │  │
│           │                  └────────┬────────┘         │  │ -cluster │  │  │
│           │                           │                  │  └──────────┘  │  │
│           ▼                           ▼                  │  ┌──────────┐  │  │
│  ┌─────────────────────────────────────────────────┐    │  │ anakin   │  │  │
│  │           RANCHER MANAGEMENT CLUSTER             │    │  │ -cluster │  │  │
│  │                                                  │    │  │ -2       │  │  │
│  │  ┌────────────────────────────────────────────┐ │    │  └──────────┘  │  │
│  │  │            FLEET CONTROLLER                 │ │    │                │  │
│  │  │                                             │ │    │                │  │
│  │  │  1. Watches gitops-fleet repo              │ │    │                │  │
│  │  │  2. Creates Cluster labels                 │ │    │                │  │
│  │  │  3. Creates GitRepo resources              │ │    │                │  │
│  │  │  4. Pulls helm-charts repo                 │ │    │                │  │
│  │  │  5. Matches clusters to releases           │ │    │                │  │
│  │  │  6. Templates values per cluster           │ │    │                │  │
│  │  │  7. Creates Bundles                        │ │    │                │  │
│  │  └────────────────────────────────────────────┘ │    │                │  │
│  │                       │                          │    │                │  │
│  │                       │ Bundles                  │    │                │  │
│  │                       ▼                          │    │                │  │
│  │  ┌────────────────────────────────────────────┐ │    │                │  │
│  │  │         FLEET AGENTS (WebSocket)           │◄┼────┼───────────────►│  │
│  │  │         Receive deployment instructions     │ │    │  Agents on    │  │
│  │  └────────────────────────────────────────────┘ │    │  each cluster  │  │
│  └──────────────────────────────────────────────────┘    └────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## How Fleet Works

### Complete Deployment Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              STEP 1: BOOTSTRAP                                   │
│                                                                                  │
│  You manually add gitops-fleet repo to Rancher:                                 │
│  Rancher UI → Continuous Delivery → Git Repos → Add                             │
│                                                                                  │
│  repo: https://github.com/saurabh-newera/gitops-fleet                           │
│  paths: [clusters, releases]                                                     │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 2: FLEET CONTROLLER SYNCS                          │
│                         (Runs on Management Cluster)                             │
│                                                                                  │
│  Fleet Controller:                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │ 1. Pulls gitops-fleet repo from GitHub                                   │    │
│  │ 2. Reads clusters/fleet.yaml → "Apply to local management cluster"      │    │
│  │ 3. Reads releases/fleet.yaml → "Apply to local management cluster"      │    │
│  │                                                                          │    │
│  │ 4. Applies clusters/*.yaml to management cluster:                        │    │
│  │    → Updates/merges labels on existing Cluster resources                 │    │
│  │    → saurabh-kubernetes-cluster gets label: release-version=v1.4.0      │    │
│  │                                                                          │    │
│  │ 5. Applies releases/*.yaml to management cluster:                        │    │
│  │    → Creates GitRepo resources: store-stack-v1.4.0, store-stack-v1.5.0  │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 3: GITREPO PROCESSING                              │
│                         (Fleet Controller)                                       │
│                                                                                  │
│  For each GitRepo (e.g., store-stack-v1.4.0):                                   │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │ 1. Read GitRepo spec:                                                    │    │
│  │    repo: https://github.com/saurabh-newera/helm-charts                  │    │
│  │    revision: v1.4.0                                                      │    │
│  │    paths: [k8s]                                                          │    │
│  │    targets: matchLabels: release-version=v1.4.0                         │    │
│  │                                                                          │    │
│  │ 2. Pull helm-charts repo (tag v1.4.0)                                   │    │
│  │                                                                          │    │
│  │ 3. Find matching clusters:                                               │    │
│  │    "Who has label release-version=v1.4.0?"                              │    │
│  │    → saurabh-kubernetes-cluster ✓                                        │    │
│  │    → anakin-cluster ✓                                                    │    │
│  │                                                                          │    │
│  │ 4. For EACH matched cluster, create a Bundle:                           │    │
│  │    - Read cluster labels (nginx-lb-ip, replicas, etc.)                  │    │
│  │    - Template the Helm values with cluster-specific data                │    │
│  │    - Package into a "Bundle" resource                                    │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 4: BUNDLE CREATION                                  │
│                         (Fleet Controller)                                       │
│                                                                                  │
│  Bundle for saurabh-kubernetes-cluster:                                         │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │ apiVersion: fleet.cattle.io/v1alpha1                                     │    │
│  │ kind: Bundle                                                             │    │
│  │ metadata:                                                                │    │
│  │   name: store-stack-v1.4.0-saurabh-kubernetes-cluster                   │    │
│  │ spec:                                                                    │    │
│  │   helm:                                                                  │    │
│  │     values:                                                              │    │
│  │       nginx-service:                                                     │    │
│  │         image:                                                           │    │
│  │           tag: "1.27.0"              ← Version-specific                  │    │
│  │         replicaCount: "2"            ← From cluster label               │    │
│  │         service:                                                         │    │
│  │           loadBalancerIP: "10.100.10.1"  ← From cluster label           │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  Fleet stores this Bundle in etcd on management cluster                         │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 5: BUNDLE DEPLOYMENT                                │
│                         (Fleet Controller → Fleet Agent)                         │
│                                                                                  │
│  ┌───────────────────────┐         WebSocket          ┌────────────────────────┐│
│  │  Management Cluster   │◄──────────────────────────►│    Edge Cluster        ││
│  │                       │     (Agent initiated)      │                        ││
│  │  Fleet Controller     │                            │  Fleet Agent           ││
│  │  ┌─────────────────┐  │                            │  ┌──────────────────┐  ││
│  │  │ "I have a Bundle│  │   ──────────────────────►  │  │ "Send me the     │  ││
│  │  │  for cluster    │  │   Bundle manifest +        │  │  Bundle for my   │  ││
│  │  │  saurabh-k8s"   │  │   Helm chart + values      │  │  cluster"        │  ││
│  │  └─────────────────┘  │                            │  └──────────────────┘  ││
│  └───────────────────────┘                            └────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 6: HELM DEPLOYMENT                                  │
│                         (Fleet Agent on Edge Cluster)                            │
│                                                                                  │
│  Fleet Agent on saurabh-kubernetes-cluster:                                     │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │ 1. Receives Bundle from management cluster                               │    │
│  │                                                                          │    │
│  │ 2. Extracts Helm chart (k8s/) and values                                │    │
│  │                                                                          │    │
│  │ 3. Runs Helm install/upgrade LOCALLY:                                   │    │
│  │    helm upgrade --install store-stack ./k8s \                           │    │
│  │      --values <templated-values.yaml>                                   │    │
│  │                                                                          │    │
│  │ 4. Helm deploys to local Kubernetes:                                    │    │
│  │    → Deployment: nginx (2 replicas)                                     │    │
│  │    → Service: nginx-lb (IP: 10.100.10.1)                                │    │
│  │    → Deployment: httpbin                                                 │    │
│  │    → Deployment: redis                                                   │    │
│  │    → StatefulSet: postgres                                               │    │
│  │                                                                          │    │
│  │ 5. Reports status back to management cluster                            │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│                         STEP 7: STATUS REPORTING                                 │
│                         (Agent → Controller)                                     │
│                                                                                  │
│  Fleet Agent reports back:                                                       │
│  ┌─────────────────────────────────────────────────────────────────────────┐    │
│  │ BundleDeployment:                                                        │    │
│  │   name: store-stack-v1.4.0                                              │    │
│  │   cluster: saurabh-kubernetes-cluster                                   │    │
│  │   status: Ready                                                          │    │
│  │   resources:                                                             │    │
│  │     - kind: Deployment, name: nginx, status: Running                    │    │
│  │     - kind: Service, name: nginx-lb, status: Active                     │    │
│  └─────────────────────────────────────────────────────────────────────────┘    │
│                                                                                  │
│  Visible in: Rancher UI → Continuous Delivery → Clusters                        │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Key Resources Created

| Step | Location | Resource | Purpose |
|------|----------|----------|---------|
| 1 | Management | GitRepo (bootstrap) | Watch gitops-fleet repo |
| 2 | Management | Cluster (labels) | Routing & configuration |
| 2 | Management | GitRepo (per version) | Define what to deploy where |
| 4 | Management | Bundle | Packaged deployment per cluster |
| 6 | Edge | Helm Release | Actual K8s resources |
| 7 | Management | BundleDeployment | Status tracking |

---

## Configuration Management

### Configuration Hierarchy

Configuration values come from multiple sources with different scopes:

```
┌─────────────────────────────────────────────────────────────────┐
│                    CONFIGURATION LAYERS                          │
│                                                                  │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Layer 1: Helm Chart Defaults (helm-charts repo)           │  │
│  │ ─────────────────────────────────────────────────────────  │  │
│  │ values.yaml in each chart                                  │  │
│  │ Example: replicaCount: 1, image.tag: "latest"             │  │
│  │ Scope: All clusters (baseline)                             │  │
│  └───────────────────────────────────────────────────────────┘  │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Layer 2: Version-Specific Values (releases/vX.Y.Z.yaml)   │  │
│  │ ─────────────────────────────────────────────────────────  │  │
│  │ Defined in GitRepo helm.values                             │  │
│  │ Example: image.tag: "1.27.0"                               │  │
│  │ Scope: All clusters on this version                        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                            ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │ Layer 3: Cluster-Specific Values (clusters/*.yaml)        │  │
│  │ ─────────────────────────────────────────────────────────  │  │
│  │ Defined as labels, templated via ${ .ClusterLabels.* }    │  │
│  │ Example: loadBalancerIP: "10.100.10.1"                    │  │
│  │ Scope: Single cluster                                      │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Label Categories

Cluster labels serve two purposes:

#### 1. Routing Labels
Used by GitRepo `clusterSelector` to determine which clusters receive a release:

```yaml
# In cluster YAML
labels:
  release-version: "v1.4.0"   # Determines which GitRepo applies

# In release YAML
clusterSelector:
  matchLabels:
    release-version: "v1.4.0"  # Matches clusters with this label
```

#### 2. Configuration Labels
Used as template variables for Helm values:

```yaml
# In cluster YAML
labels:
  nginx-lb-ip: "10.100.10.1"
  nginx-replicas: "2"

# In release YAML (templated)
values:
  nginx-service:
    replicaCount: "${ .ClusterLabels.nginx-replicas }"
    service:
      loadBalancerIP: "${ .ClusterLabels.nginx-lb-ip }"
```

### Available Configuration Variables

| Category | Label | Description | Example |
|----------|-------|-------------|---------|
| **Routing** | `release-version` | Which release to deploy | `v1.4.0` |
| **Networking** | `nginx-lb-ip` | LoadBalancer IP for nginx | `10.100.10.1` |
| | `postgres-lb-ip` | LoadBalancer IP for postgres | `10.100.10.2` |
| | `httpbin-nodeport` | NodePort for httpbin | `30080` |
| **Scaling** | `nginx-replicas` | Nginx replica count | `2` |
| | `httpbin-replicas` | Httpbin replica count | `2` |
| | `redis-replicas` | Redis replica count | `1` |
| | `postgres-replicas` | Postgres replica count | `1` |
| **Storage** | `redis-memory` | Redis max memory | `256mb` |
| | `postgres-storage-size` | PVC size for postgres | `20Gi` |
| | `postgres-storage-class` | Storage class | `longhorn` |
| **Resources** | `nginx-cpu-limit` | CPU limit for nginx | `200m` |
| | `nginx-memory-limit` | Memory limit for nginx | `256Mi` |
| **Environment** | `app-env` | Application environment | `production` |
| | `log-level` | Logging level | `info` |
| **Database** | `postgres-db-name` | Database name | `myapp_prod` |
| | `postgres-user` | Database user | `myapp_admin` |

---

## Release Management

### Current Releases

| Release | Status | Clusters | Helm Charts Version |
|---------|--------|----------|---------------------|
| v1.4.0 | Stable | saurabh-kubernetes-cluster, anakin-cluster | nginx:1.27.0, redis:7.2.0 |
| v1.5.0 | Pilot | anakin-cluster-2 | nginx:1.28.0, redis:7.4.0 |

### Release Lifecycle

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   DEVELOP    │────►│    PILOT     │────►│    STABLE    │────►│   RETIRED    │
│              │     │              │     │              │     │              │
│ - New code   │     │ - 1-2 test   │     │ - All prod   │     │ - No clusters│
│ - In helm-   │     │   clusters   │     │   clusters   │     │ - Can delete │
│   charts     │     │ - Validation │     │ - Customer   │     │   GitRepo    │
│   repo       │     │              │     │   approved   │     │              │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

---

## Upgrade Process

### Promoting a Cluster to a New Version

**Scenario:** Promote `anakin-cluster` from v1.4.0 to v1.5.0

#### Step 1: Verify v1.5.0 is tested
Ensure `anakin-cluster-2` (pilot) is running v1.5.0 successfully.

#### Step 2: Edit cluster configuration

```bash
# Edit the cluster file
vim clusters/anakin-cluster.yaml
```

Change the release-version label:

```yaml
# Before
labels:
  release-version: "v1.4.0"

# After
labels:
  release-version: "v1.5.0"
```

#### Step 3: Commit and push

```bash
git add clusters/anakin-cluster.yaml
git commit -m "Promote anakin-cluster to v1.5.0"
git push origin main
```

#### Step 4: Fleet automatically deploys

Fleet will:
1. Detect the label change
2. Remove cluster from v1.4.0 GitRepo targeting
3. Add cluster to v1.5.0 GitRepo targeting
4. Deploy v1.5.0 Helm charts to anakin-cluster

#### Step 5: Verify deployment

```bash
# Check in Rancher UI
Continuous Delivery → Clusters → anakin-cluster

# Or via kubectl on management cluster
kubectl get bundledeployments -n fleet-default | grep anakin-cluster
```

### Rollback Process

To rollback, simply change the label back:

```yaml
labels:
  release-version: "v1.4.0"  # Rollback to stable
```

Commit and push. Fleet will redeploy the previous version.

---

## Adding a New Cluster

### Step 1: Register cluster in Rancher

1. Go to Rancher UI → Cluster Management → Import Existing
2. Follow the registration process
3. Note the cluster name (must match exactly)

### Step 2: Create cluster configuration file

Create `clusters/<cluster-name>.yaml`:

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: Cluster
metadata:
  name: <cluster-name>          # Must match Rancher cluster name exactly
  namespace: fleet-default
  labels:
    # Routing
    release-version: "v1.4.0"   # Start with stable version
    
    # Cluster-specific configuration
    nginx-lb-ip: "<cluster-ip>"
    nginx-replicas: "1"
    # ... add all required labels
```

### Step 3: Commit and push

```bash
git add clusters/<cluster-name>.yaml
git commit -m "Add new cluster: <cluster-name>"
git push origin main
```

### Step 4: Verify

Fleet will automatically apply labels and deploy the release.

---

## Adding a New Release

### Step 1: Tag helm-charts repo

```bash
cd helm-charts
git tag v1.6.0
git push origin v1.6.0
```

### Step 2: Create release GitRepo

Create `releases/v1.6.0.yaml`:

```yaml
apiVersion: fleet.cattle.io/v1alpha1
kind: GitRepo
metadata:
  name: store-stack-v1.6.0
  namespace: fleet-default
spec:
  repo: https://github.com/saurabh-newera/helm-charts
  revision: "v1.6.0"
  paths:
    - k8s
  targets:
    - name: v1.6.0-clusters
      clusterSelector:
        matchLabels:
          release-version: "v1.6.0"
      helm:
        releaseName: store-stack
        values:
          # Update version-specific values
          nginx-service:
            image:
              tag: "1.29.0"
          # ... cluster-specific templating same as other versions
```

### Step 3: Deploy to pilot cluster

Update a test cluster to use v1.6.0:

```yaml
# clusters/anakin-cluster-2.yaml
labels:
  release-version: "v1.6.0"
```

### Step 4: Validate and promote

After testing, promote other clusters by changing their `release-version` label.

---

## Troubleshooting

### Check Fleet Status

```bash
# On management cluster
kubectl get gitrepos -n fleet-default
kubectl get bundles -n fleet-default
kubectl get bundledeployments -n fleet-default
kubectl get clusters.fleet.cattle.io -n fleet-default
```

### Common Issues

#### Labels not applying to existing cluster

- Ensure `metadata.name` matches exactly (case-sensitive)
- Check `clusters/fleet.yaml` is targeting management cluster
- Verify gitops-fleet repo is configured in Rancher

#### Deployment not reaching cluster

- Check cluster agent is connected: `kubectl get clusters.fleet.cattle.io -n fleet-default`
- Verify label selector matches: compare cluster labels with GitRepo selector
- Check bundle status: `kubectl get bundles -n fleet-default -o yaml`

#### Helm values not templating correctly

- Label values must be strings (even numbers: `"2"` not `2`)
- Check template syntax: `${ .ClusterLabels.label-name }`
- Use defaults: `${ .ClusterLabels.label | default "value" }`

### Useful Commands

```bash
# View cluster labels
kubectl get clusters.fleet.cattle.io <name> -n fleet-default -o jsonpath='{.metadata.labels}'

# View bundle for a cluster
kubectl get bundles -n fleet-default -l fleet.cattle.io/cluster=<cluster-name>

# View deployment status
kubectl get bundledeployments -n fleet-default -o wide

# Force re-sync
kubectl annotate gitrepo <name> -n fleet-default reconcile.fleet.cattle.io/force=true --overwrite
```

---

## Quick Reference

### File Locations

| What | Where |
|------|-------|
| Cluster config | `clusters/<cluster-name>.yaml` |
| Release definition | `releases/v<X.Y.Z>.yaml` |
| Helm charts | `helm-charts` repo (separate) |

### Key Labels

| Label | Purpose |
|-------|---------|
| `release-version` | Which release to deploy |
| `nginx-lb-ip` | LoadBalancer IP |
| `*-replicas` | Replica counts |

### Promotion Checklist

- [ ] New version tested on pilot cluster
- [ ] Customer approval obtained
- [ ] Change `release-version` label in cluster YAML
- [ ] Commit and push
- [ ] Verify deployment in Rancher UI
- [ ] Monitor for issues

---

## Alternative Approaches

> **Note:** This repository demonstrates ONE way of managing Fleet deployments. Different organizations may require different approaches based on their structure, compliance requirements, and scale.

### Deployment Models

| Model | Description | Best For |
|-------|-------------|----------|
| **Enterprise** | Single org, centralized control, uniform upgrades | Internal IT, single company |
| **Business Unit (BU)** | Multiple teams/divisions with autonomy, separate release cadences | Large enterprises with independent departments |
| **OEM** | White-label multi-tenant, customer-specific configs, strict isolation | SaaS providers, managed service providers |

### Configuration Management Options

| Approach | Description |
|----------|-------------|
| **Labels on Clusters** | All config as labels (this repo) |
| **Separate Values Files** | Per-cluster YAML files for complex values |
| **Hierarchical/Kustomize** | Base + overlays for DRY configuration |
| **External Store** | Vault/ConfigMaps for dynamic config |

### Upgrade Process Options

| Approach | Description |
|----------|-------------|
| **Version Label** | Change cluster label to upgrade (this repo) |
| **Staged Rollout** | Percentage-based progressive deployment |
| **Branch-Based** | Different branches for different environments |
| **Approval Gates** | Paused deployments awaiting external approval |

### Repository Architecture Options

| Approach | Description |
|----------|-------------|
| **Monorepo** | Charts + config + infra in one repo |
| **Polyrepo** | Separate repos for charts vs config (this repo) |
| **App-of-Apps** | Each application in its own repo |

### Chart Source Options

| Source | Description |
|--------|-------------|
| **Git Repository** | Charts stored in Git (this repo) |
| **Helm Repository** | OCI registry or HTTP Helm repo |
| **Hybrid** | Git repo with Helm dependencies |

### Deployment Tool Options

| Tool | Use Case |
|------|----------|
| **Helm** | Templating, dependencies, community charts (this repo) |
| **Kustomize** | Patching, overlays, plain YAML |
| **Raw YAML** | Simple static manifests |

---

## Contact

For issues with this repository, please open a GitHub issue or contact the platform team.
