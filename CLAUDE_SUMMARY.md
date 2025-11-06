# Kubernetes Internals - Comprehensive Lab Summary

## Table of Contents
1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Component Deep Dive](#component-deep-dive)
4. [Security & PKI Infrastructure](#security--pki-infrastructure)
5. [Networking](#networking)
6. [Data Flow Examples](#data-flow-examples)
7. [Troubleshooting Journey](#troubleshooting-journey)
8. [Key Learnings](#key-learnings)
9. [Hands-On Exercises](#hands-on-exercises)

---

## Overview

### What We Built

A fully functional Kubernetes cluster from scratch with:
- **Infrastructure**: 4 VMs (1 jumpbox, 1 control plane, 2 worker nodes)
- **Kubernetes Version**: v1.32.3
- **Container Runtime**: containerd 2.1.0-beta.0
- **Network**: Custom CNI bridge networking with pod CIDR routing
- **Security**: Complete PKI infrastructure with mutual TLS
- **Storage**: etcd with encryption at rest

### Cluster Topology

```
┌─────────────────────────────────────────────────────────────┐
│                         jumpbox                              │
│                    192.168.56.10                             │
│  - kubectl configured for remote access                      │
│  - SSH bastion for all nodes                                 │
└─────────────────────────────────────────────────────────────┘
                             │
                             │
        ┌────────────────────┼────────────────────┐
        │                    │                    │
        ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   server     │    │   node-0     │    │   node-1     │
│ 192.168.56.11│    │192.168.56.21 │    │192.168.56.22 │
│              │    │              │    │              │
│ Control Plane│    │ Worker Node  │    │ Worker Node  │
│ - apiserver  │    │ - kubelet    │    │ - kubelet    │
│ - scheduler  │    │ - kube-proxy │    │ - kube-proxy │
│ - controller │    │ - containerd │    │ - containerd │
│ - etcd       │    │              │    │              │
│              │    │ Pod CIDR:    │    │ Pod CIDR:    │
│              │    │ 10.200.0.0/24│    │ 10.200.1.0/24│
└──────────────┘    └──────────────┘    └──────────────┘
```

---

## Architecture

### Kubernetes Components Overview

Kubernetes follows a **control plane + worker nodes** architecture:

```
┌────────────────────────────────────────────────────────────┐
│                    CONTROL PLANE (server)                   │
├────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │    etcd      │  │ kube-apiserver│  │  scheduler   │    │
│  │              │  │               │  │              │    │
│  │ Distributed  │◄─┤  REST API     │◄─┤ Pod→Node     │    │
│  │ Key-Value    │  │  Validation   │  │ Assignment   │    │
│  │ Store        │  │  Auth/AuthZ   │  │              │    │
│  └──────────────┘  └───────┬───────┘  └──────────────┘    │
│                            │                               │
│                            │      ┌──────────────┐         │
│                            │      │  controller  │         │
│                            │      │  manager     │         │
│                            └─────►│              │         │
│                                   │ Reconciliation│         │
│                                   │ Loops        │         │
│                                   └──────────────┘         │
└────────────────────────────────────────────────────────────┘
                                 │
                                 │ (Secure TLS)
                                 │
        ┌────────────────────────┴────────────────────┐
        │                                             │
┌───────▼──────────────────┐              ┌──────────▼──────────────┐
│   WORKER NODE (node-0)   │              │  WORKER NODE (node-1)   │
├──────────────────────────┤              ├─────────────────────────┤
│                          │              │                         │
│  ┌────────────────────┐  │              │  ┌────────────────────┐ │
│  │     kubelet        │  │              │  │     kubelet        │ │
│  │                    │  │              │  │                    │ │
│  │ - Pod lifecycle    │  │              │  │ - Pod lifecycle    │ │
│  │ - Node registration│  │              │  │ - Node registration│ │
│  │ - Health reporting │  │              │  │ - Health reporting │ │
│  └─────────┬──────────┘  │              │  └─────────┬──────────┘ │
│            │             │              │            │            │
│            ▼             │              │            ▼            │
│  ┌────────────────────┐  │              │  ┌────────────────────┐ │
│  │    containerd      │  │              │  │    containerd      │ │
│  │                    │  │              │  │                    │ │
│  │ - Container runtime│  │              │  │ - Container runtime│ │
│  │ - Image management │  │              │  │ - Image management │ │
│  │ - CRI interface    │  │              │  │ - CRI interface    │ │
│  └────────────────────┘  │              │  └────────────────────┘ │
│                          │              │                         │
│  ┌────────────────────┐  │              │  ┌────────────────────┐ │
│  │    kube-proxy      │  │              │  │    kube-proxy      │ │
│  │                    │  │              │  │                    │ │
│  │ - iptables rules   │  │              │  │ - iptables rules   │ │
│  │ - Service routing  │  │              │  │ - Service routing  │ │
│  └────────────────────┘  │              │  └────────────────────┘ │
│                          │              │                         │
│  ┌────────────────────┐  │              │  ┌────────────────────┐ │
│  │    CNI Plugins     │  │              │  │    CNI Plugins     │ │
│  │                    │  │              │  │                    │ │
│  │ - bridge (cni0)    │  │              │  │ - bridge (cni0)    │ │
│  │ - Pod networking   │  │              │  │ - Pod networking   │ │
│  └────────────────────┘  │              │  └────────────────────┘ │
└──────────────────────────┘              └─────────────────────────┘
```

---

## Component Deep Dive

### Control Plane Components

#### 1. **etcd** - The Cluster Database

**Location**: `/usr/local/bin/etcd`
**Config**: `/etc/systemd/system/etcd.service`
**Data Dir**: `/var/lib/etcd`

**Responsibilities**:
- Stores all cluster state (nodes, pods, services, secrets, config maps, etc.)
- Provides strong consistency guarantees (Raft consensus)
- Supports watch operations for real-time updates
- Encrypts sensitive data at rest (secrets)

**Key Concepts**:
- **Consensus Algorithm**: Uses Raft protocol for leader election and data replication
- **Key-Value Store**: All Kubernetes objects stored with keys like `/registry/pods/default/my-pod`
- **Encryption at Rest**: Configured via `EncryptionConfiguration` to encrypt secrets using AES-CBC

**In Our Setup**:
```bash
# etcd runs on single node listening on localhost
--listen-client-urls http://127.0.0.1:2379
--data-dir=/var/lib/etcd

# Data is encrypted using encryption-config.yaml
# Secrets are stored with prefix: k8s:enc:aescbc:v1:key1
```

**What Gets Stored**:
```
/registry/
  ├── pods/
  │   └── default/
  │       └── nginx-xxx
  ├── secrets/
  │   └── default/
  │       └── kubernetes-the-hard-way  (encrypted)
  ├── services/
  ├── deployments/
  └── ...
```

---

#### 2. **kube-apiserver** - The Front Door

**Location**: `/usr/local/bin/kube-apiserver`
**Config**: `/etc/systemd/system/kube-apiserver.service`
**Listen Address**: `https://192.168.56.11:6443` and `https://127.0.0.1:6443`

**Responsibilities**:
- Exposes Kubernetes REST API
- Validates and processes API requests
- Authenticates and authorizes requests
- Communicates with etcd (only component that talks to etcd directly)
- Serves as the central hub for all cluster communication

**Key Concepts**:
- **Authentication**: Validates client certificates (mutual TLS)
- **Authorization**: RBAC policies determine what authenticated users can do
- **Admission Control**: Mutates/validates requests before persisting to etcd
- **Watch API**: Allows clients to subscribe to resource changes

**In Our Setup**:
```bash
# TLS Configuration
--client-ca-file=/var/lib/kubernetes/ca.crt
--tls-cert-file=/var/lib/kubernetes/kube-api-server.crt
--tls-private-key-file=/var/lib/kubernetes/kube-api-server.key

# etcd Connection
--etcd-servers=http://127.0.0.1:2379

# Kubelet Communication
--kubelet-certificate-authority=/var/lib/kubernetes/ca.crt
--kubelet-client-certificate=/var/lib/kubernetes/kube-api-server.crt
--kubelet-client-key=/var/lib/kubernetes/kube-api-server.key

# Encryption at Rest
--encryption-provider-config=/var/lib/kubernetes/encryption-config.yaml

# Service Account Keys
--service-account-key-file=/var/lib/kubernetes/service-accounts.crt
--service-account-signing-key-file=/var/lib/kubernetes/service-accounts.key
```

**API Request Flow**:
```
Client Request
    ↓
1. TLS Termination (verify client cert)
    ↓
2. Authentication (identify user)
    ↓
3. Authorization (check RBAC permissions)
    ↓
4. Admission Controllers (validate/mutate)
    ↓
5. Validation (schema validation)
    ↓
6. etcd Write/Read
    ↓
Response to Client
```

---

#### 3. **kube-scheduler** - Pod Placement Engine

**Location**: `/usr/local/bin/kube-scheduler`
**Config**: `/etc/systemd/system/kube-scheduler.service`
**Kubeconfig**: `/var/lib/kubernetes/kube-scheduler.kubeconfig`

**Responsibilities**:
- Watches for newly created pods with no assigned node
- Selects best node for pod placement based on:
  - Resource requirements (CPU, memory)
  - Node affinity/anti-affinity rules
  - Taints and tolerations
  - Data locality
  - Resource availability

**How It Works**:
```
1. Watch API for unscheduled pods (pod.spec.nodeName == "")
2. Filter nodes (find feasible nodes)
   - Enough resources?
   - Node selector matches?
   - Tolerates taints?
3. Score nodes (rank feasible nodes)
   - Spread pods evenly
   - Prefer least requested resources
   - Consider affinity rules
4. Bind pod to highest-scoring node
   - Update pod.spec.nodeName via API
```

**In Our Setup**:
```bash
# Connects to API server via kubeconfig
--kubeconfig=/var/lib/kubernetes/kube-scheduler.kubeconfig

# The kubeconfig points to https://127.0.0.1:6443
# Uses client certificate: system:kube-scheduler
```

**What We Learned**:
- Scheduler had TLS certificate verification issues initially
- Fixed by regenerating `kube-scheduler.kubeconfig` with fresh CA certificate
- Scheduler only makes decisions; kubelet actually starts the pod

---

#### 4. **kube-controller-manager** - The Reconciliation Loop

**Location**: `/usr/local/bin/kube-controller-manager`
**Config**: `/etc/systemd/system/kube-controller-manager.service`
**Kubeconfig**: `/var/lib/kubernetes/kube-controller-manager.kubeconfig`

**Responsibilities**:
- Runs multiple controllers in one process:
  - **Node Controller**: Monitors node health, marks nodes as NotReady
  - **Replication Controller**: Ensures desired number of pod replicas
  - **Endpoints Controller**: Populates endpoint objects (joins services & pods)
  - **Service Account Controller**: Creates default service accounts
  - **Namespace Controller**: Handles namespace lifecycle
  - And many more...

**How Controllers Work** (Control Loop Pattern):
```go
for {
  desiredState := getDesiredStateFromAPI()
  currentState := getCurrentStateFromAPI()

  if desiredState != currentState {
    takeActionToReconcile()
  }

  sleep(resyncPeriod)
}
```

**Example - Deployment Controller**:
```
1. User creates Deployment (replicas: 3)
2. Deployment controller sees deployment
3. Creates ReplicaSet with 3 replicas
4. ReplicaSet controller sees ReplicaSet
5. Creates 3 Pods
6. Scheduler assigns pods to nodes
7. Kubelet starts pods on nodes
```

**In Our Setup**:
```bash
--kubeconfig=/var/lib/kubernetes/kube-controller-manager.kubeconfig
--service-account-private-key-file=/var/lib/kubernetes/service-accounts.key
--root-ca-file=/var/lib/kubernetes/ca.crt
--cluster-signing-cert-file=/var/lib/kubernetes/ca.crt
--cluster-signing-key-file=/var/lib/kubernetes/ca.key
```

---

### Worker Node Components

#### 5. **kubelet** - The Node Agent

**Location**: `/usr/local/bin/kubelet`
**Config**: `/etc/systemd/system/kubelet.service`
**Kubeconfig**: `/var/lib/kubelet/kubeconfig`
**Certificate**: `/var/lib/kubelet/kubelet.crt` and `kubelet.key`

**Responsibilities**:
- Registers node with API server
- Watches API server for pods assigned to its node
- Manages pod lifecycle:
  - Pulls container images
  - Starts/stops containers via CRI (Container Runtime Interface)
  - Runs liveness/readiness probes
  - Reports pod status back to API server
- Manages volumes and secrets
- Exposes metrics and logs

**Key Concepts**:
- **PodSpec**: Kubelet receives pod definitions and ensures containers are running
- **CRI (Container Runtime Interface)**: Talks to containerd via gRPC
- **CNI (Container Network Interface)**: Calls CNI plugins to set up pod networking
- **Node Status**: Regularly sends heartbeats and node status to API server

**In Our Setup**:
```bash
# Identity
--kubeconfig=/var/lib/kubelet/kubeconfig
--tls-cert-file=/var/lib/kubelet/kubelet.crt
--tls-private-key-file=/var/lib/kubelet/kubelet.key

# Container Runtime
--container-runtime-endpoint=unix:///var/run/containerd/containerd.sock

# Networking
--network-plugin=cni
--cni-bin-dir=/opt/cni/bin
--cni-conf-dir=/etc/cni/net.d

# Configuration
--config=/var/lib/kubelet/kubelet-config.yaml
--register-node=true
```

**Certificate Requirements**:
- Must have node IP address in Subject Alternative Names (SAN)
- Common Name (CN): `system:node:node-0`
- Organization (O): `system:nodes`
- Must include both `clientAuth` and `serverAuth` extended key usage

**What We Fixed**:
```
Initial problem: Kubelet certs only had 127.0.0.1 in SANs
Fix: Regenerated certs with actual node IPs (192.168.56.21, 192.168.56.22)
Result: API server can now verify kubelet's certificate when doing kubectl exec
```

---

#### 6. **containerd** - The Container Runtime

**Location**: `/usr/local/bin/containerd`, `/usr/local/bin/runc`
**Config**: `/etc/containerd/config.toml`
**Socket**: `/var/run/containerd/containerd.sock`

**Responsibilities**:
- Manages container lifecycle (create, start, stop, delete)
- Pulls and stores container images
- Manages container storage (overlay filesystems)
- Implements CRI for kubelet integration
- Uses runc as the OCI runtime

**Architecture**:
```
kubelet
   │ (CRI gRPC)
   ↓
containerd
   │ (shim API)
   ↓
containerd-shim
   │ (OCI runtime spec)
   ↓
runc
   │
   ↓
Linux Kernel (namespaces, cgroups)
```

**In Our Setup**:
```toml
version = 2

[plugins."io.containerd.grpc.v1.cri"]
  [plugins."io.containerd.grpc.v1.cri".containerd]
    [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
      runtime_type = "io.containerd.runc.v2"
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
        SystemdCgroup = true
```

---

#### 7. **kube-proxy** - Service Networking

**Location**: `/usr/local/bin/kube-proxy`
**Config**: `/etc/systemd/system/kube-proxy.service`
**Kubeconfig**: `/var/lib/kube-proxy/kubeconfig`

**Responsibilities**:
- Implements Kubernetes Service abstraction
- Watches API server for Service and Endpoint changes
- Programs iptables rules (or IPVS) for service routing
- Handles NodePort, ClusterIP, and LoadBalancer services

**How Services Work**:
```
1. User creates Service (type: NodePort, port: 80)
2. API server assigns ClusterIP (e.g., 10.32.0.10)
3. kube-proxy watches and sees new service
4. kube-proxy programs iptables rules:
   - NAT rule: ClusterIP:80 → Backend Pod IPs
   - NAT rule: NodeIP:NodePort → Backend Pod IPs
5. Traffic to service IP is load-balanced to pods
```

**iptables Rules Example**:
```bash
# Traffic to ClusterIP:80 goes to KUBE-SVC-XXX chain
-A KUBE-SERVICES -d 10.32.0.10/32 -p tcp -m tcp --dport 80 -j KUBE-SVC-XXX

# NodePort: Traffic to any node IP on NodePort goes to service
-A KUBE-NODEPORTS -p tcp -m tcp --dport 31834 -j KUBE-SVC-XXX

# Load balance to backend pods (round-robin via statistic module)
-A KUBE-SVC-XXX -m statistic --mode random --probability 0.5 -j KUBE-SEP-POD1
-A KUBE-SVC-XXX -j KUBE-SEP-POD2
```

---

#### 8. **CNI Plugins** - Pod Networking

**Location**: `/opt/cni/bin/` (bridge, host-local, loopback)
**Config**: `/etc/cni/net.d/10-bridge.conf`, `/etc/cni/net.d/99-loopback.conf`

**Responsibilities**:
- Set up network namespace for each pod
- Create virtual network interfaces
- Assign IP addresses to pods
- Configure routes and bridge

**Bridge Plugin Configuration** (node-0):
```json
{
  "cniVersion": "1.0.0",
  "name": "bridge",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "ranges": [[{"subnet": "10.200.0.0/24"}]],
    "routes": [{"dst": "0.0.0.0/0"}]
  }
}
```

**How CNI Works**:
```
1. Kubelet calls CNI plugin when creating pod
2. CNI plugin:
   a. Creates veth pair (virtual ethernet pair)
   b. One end in pod's network namespace
   c. Other end connected to cni0 bridge
   d. Assigns IP from CIDR range (10.200.0.0/24)
   e. Sets up default route in pod
   f. Returns IP to kubelet
3. Pod now has network connectivity
```

**Network Topology on Worker Node**:
```
┌─────────────────────────────────────────┐
│           Linux Kernel (node-0)          │
│                                          │
│  ┌──────┐         ┌──────┐              │
│  │ pod1 │         │ pod2 │              │
│  │ ns1  │         │ ns2  │              │
│  └──┬───┘         └───┬──┘              │
│     │ veth0           │ veth0           │
│     │ 10.200.0.2      │ 10.200.0.3      │
│  ───┴─────────────────┴────             │
│         cni0 bridge                      │
│         10.200.0.1                       │
│              │                           │
│              │                           │
│         ─────┴─────                      │
│           eth1                           │
│       192.168.56.21                      │
└──────────┬───────────────────────────────┘
           │
           │ (static routes to other nodes)
           │
      Physical Network
```

**What We Fixed**:
```
Initial problem: CNI config had literal "SUBNET" placeholder
Fix: Replaced with actual pod CIDRs
  - node-0: 10.200.0.0/24
  - node-1: 10.200.1.0/24
Result: Pods could be created successfully
```

---

## Security & PKI Infrastructure

### Certificate Authority (CA)

**Purpose**: Root of trust for all cluster certificates

**Files**:
- `/root/kubernetes-the-hard-way/ca.crt` (public certificate)
- `/root/kubernetes-the-hard-way/ca.key` (private key - keep secret!)

**Specification**:
```
Subject: C=US, ST=Washington, L=Seattle, CN=CA
Key: RSA 4096-bit
Validity: 10 years
```

**What It Signs**:
- All component certificates (API server, scheduler, controller-manager)
- All node certificates (kubelet)
- All client certificates (admin, kube-proxy)

---

### Mutual TLS (mTLS) Authentication

Kubernetes uses mutual TLS for secure communication between components.

#### How mTLS Works

**Traditional TLS (HTTPS)**:
- Client verifies server's identity via certificate
- Server doesn't verify client

**Mutual TLS**:
- Client verifies server's certificate
- Server also verifies client's certificate
- Both parties authenticate each other

#### Example: Scheduler → API Server Communication

**Your Question**: "If the k8s API server receives a request from node-1, node-1 claims 'I am node-1'. The k8s API server checks node-1's request signature which node-1 signed with its private key. The API server checks this with node-1's public key?"

**Answer**: Here's the complete flow:

```
┌──────────────────────────────────────────────────────────────┐
│                    TLS Handshake Phase                        │
└──────────────────────────────────────────────────────────────┘

node-1                                    API Server
  │                                           │
  │ 1. ClientHello                           │
  │──────────────────────────────────────────>│
  │                                           │
  │                         2. ServerHello    │
  │                         + Server Cert     │
  │<──────────────────────────────────────────│
  │                                           │
  │ 3. Verify Server Cert:                   │
  │    - Check signature using CA public key  │
  │    - Verify CN=kube-apiserver            │
  │    - Check cert not expired              │
  │                                           │
  │ 4. Send Client Cert                      │
  │    (node-1.crt)                           │
  │──────────────────────────────────────────>│
  │                                           │
  │                         5. Verify Client: │
  │                         - Check signature │
  │                         - CN=system:node:│
  │                           node-1          │
  │                         - O=system:nodes  │
  │                         - Check SANs      │
  │                                           │
  │ 6. Both sides derive symmetric session key│
  │<═════════════════════════════════════════>│
  │                                           │

┌──────────────────────────────────────────────────────────────┐
│              Encrypted Communication Phase                    │
└──────────────────────────────────────────────────────────────┘

  │ 7. API Request (encrypted with session key)│
  │    GET /api/v1/pods                        │
  │──────────────────────────────────────────>│
  │                                           │
  │                    8. Check Authorization:│
  │                    - User: system:node:   │
  │                      node-1               │
  │                    - RBAC: Can node-1     │
  │                      read pods?           │
  │                                           │
  │              9. Response (encrypted)      │
  │<──────────────────────────────────────────│
```

**Key Points**:

1. **Certificate Signing**: Each certificate is signed by the CA's private key
2. **Verification**: Receivers verify certificates using CA's public key (ca.crt)
3. **Identity**: Certificate's Subject (CN, O) identifies the component
4. **Session Encryption**: After mutual authentication, symmetric encryption is used for actual data

**Certificate Verification Steps**:
```
1. Extract CA signature from certificate
2. Decrypt signature using CA public key → get hash1
3. Hash the certificate data → get hash2
4. If hash1 == hash2, certificate is valid and signed by CA
5. Check certificate hasn't expired
6. Check Subject matches expected identity
```

---

### Certificate Inventory

#### Component Certificates

| Component | Location | CN | O | Key Usage |
|-----------|----------|-----|---|-----------|
| API Server | `/var/lib/kubernetes/` | `kube-apiserver` | - | serverAuth, clientAuth |
| Controller Manager | `/var/lib/kubernetes/` | `system:kube-controller-manager` | `system:kube-controller-manager` | clientAuth |
| Scheduler | `/var/lib/kubernetes/` | `system:kube-scheduler` | `system:kube-scheduler` | clientAuth |
| Admin | `/root/.kube/config` | `admin` | `system:masters` | clientAuth |
| Service Accounts | `/var/lib/kubernetes/` | `service-accounts` | - | Key signing |

#### Node Certificates

| Node | Location | CN | O | SANs | Key Usage |
|------|----------|-----|---|------|-----------|
| node-0 | `/var/lib/kubelet/` | `system:node:node-0` | `system:nodes` | DNS:node-0, DNS:node-0.kubernetes.local, IP:127.0.0.1, IP:192.168.56.21 | clientAuth, serverAuth |
| node-1 | `/var/lib/kubelet/` | `system:node:node-1` | `system:nodes` | DNS:node-1, DNS:node-1.kubernetes.local, IP:127.0.0.1, IP:192.168.56.22 | clientAuth, serverAuth |

#### Client Certificates

| Client | Location | CN | O | Purpose |
|--------|----------|-----|---|---------|
| kube-proxy | `/var/lib/kube-proxy/` | `system:kube-proxy` | `system:node-proxier` | API access from worker nodes |

**Why node-0 needs IP:192.168.56.21 in SANs**:
- When API server connects to kubelet (for `kubectl exec`, `kubectl logs`)
- API server connects to `https://node-0:10250` (resolves to 192.168.56.21)
- API server verifies kubelet's certificate has matching SAN
- Without it: `x509: certificate signed by unknown authority` error

---

### Kubeconfig Files

Kubeconfig files contain:
1. Cluster information (API server URL, CA certificate)
2. User credentials (client certificate & key)
3. Context (which cluster + user to use)

**Structure**:
```yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    certificate-authority-data: <base64-encoded-ca.crt>
    server: https://server.kubernetes.local:6443
  name: kubernetes-the-hard-way
users:
- name: system:node:node-0
  user:
    client-certificate-data: <base64-encoded-node-0.crt>
    client-key-data: <base64-encoded-node-0.key>
contexts:
- context:
    cluster: kubernetes-the-hard-way
    user: system:node:node-0
  name: default
current-context: default
```

**Important Distinction**:
- **Control plane components** connect to API server on `127.0.0.1:6443` (localhost)
- **Worker nodes and external clients** connect to `server.kubernetes.local:6443` (192.168.56.11)

---

## Networking

### Pod Networking Model

Kubernetes networking requirements:
1. All pods can communicate with each other without NAT
2. All nodes can communicate with all pods without NAT
3. Pod sees its own IP address (no NAT involved)

### Our Implementation

**Pod CIDR Allocation**:
- node-0: `10.200.0.0/24` (256 IPs for pods)
- node-1: `10.200.1.0/24` (256 IPs for pods)

**Network Flow**:

#### Same-Node Pod Communication
```
Pod A (10.200.0.2) → Pod B (10.200.0.3) on node-0

Pod A netns → veth → cni0 bridge → veth → Pod B netns
```

#### Cross-Node Pod Communication
```
Pod A (10.200.0.2) on node-0 → Pod C (10.200.1.2) on node-1

Pod A netns
    ↓ veth
cni0 bridge (10.200.0.1)
    ↓ routing table: 10.200.1.0/24 via 192.168.56.22
eth1 (192.168.56.21)
    ↓ physical network
eth1 (192.168.56.22) on node-1
    ↓ routing table: 10.200.1.0/24 → cni0
cni0 bridge (10.200.1.1)
    ↓ veth
Pod C netns (10.200.1.2)
```

**Static Routes Configured**:

On **server**:
```bash
ip route add 10.200.0.0/24 via 192.168.56.21 dev eth1
ip route add 10.200.1.0/24 via 192.168.56.22 dev eth1
```

On **node-0**:
```bash
ip route add 10.200.1.0/24 via 192.168.56.22 dev eth1
```

On **node-1**:
```bash
ip route add 10.200.0.0/24 via 192.168.56.21 dev eth1
```

### Service Networking

**Service Types**:

1. **ClusterIP** (default):
   - Virtual IP only accessible within cluster
   - kube-proxy creates iptables rules
   - Load balances to backend pods

2. **NodePort**:
   - Opens port on all nodes (30000-32767)
   - Traffic to NodeIP:NodePort → Service → Pods
   - Our nginx service: port 31834

3. **LoadBalancer**:
   - Cloud provider provisions external load balancer
   - Routes to NodePort

**How NodePort Works**:
```
External Client
    ↓
http://192.168.56.21:31834
    ↓
iptables KUBE-NODEPORTS chain
    ↓
DNAT to Service ClusterIP
    ↓
iptables KUBE-SVC-XXX chain
    ↓
Load balance to backend pods
    ↓
DNAT to Pod IP (10.200.1.5:80)
    ↓
Routing to pod network
    ↓
Pod receives traffic
```

---

## Data Flow Examples

### Example 1: Creating a Pod

```
1. User: kubectl create -f pod.yaml
   ↓
2. kubectl sends POST to API server with pod spec
   ↓
3. API Server:
   - Authenticates kubectl (checks client cert)
   - Authorizes request (RBAC check)
   - Validates pod spec
   - Encrypts secret data (if any)
   - Writes pod to etcd
   ↓
4. Scheduler (watching API):
   - Sees new pod with no node assignment
   - Filters nodes (which can run this pod?)
   - Scores nodes (which is best?)
   - Binds pod to selected node (updates pod.spec.nodeName)
   ↓
5. Kubelet on selected node (watching API):
   - Sees pod assigned to its node
   - Pulls container image (via containerd)
   - Creates pod sandbox (network namespace)
   - Calls CNI plugins to set up networking
   - Starts containers (via CRI → containerd → runc)
   - Reports pod status to API server
   ↓
6. API Server:
   - Updates pod status in etcd (Running)
   ↓
7. Endpoints Controller (watching API):
   - If pod matches a service selector
   - Adds pod IP to Endpoints object
   ↓
8. kube-proxy (watching API):
   - Sees endpoint change
   - Updates iptables rules
```

### Example 2: kubectl exec Command

```
1. User: kubectl exec -it nginx-pod -- bash
   ↓
2. kubectl:
   - Reads kubeconfig
   - Connects to API server with client cert
   - Sends exec request
   ↓
3. API Server:
   - Authenticates kubectl
   - Authorizes exec permission (RBAC)
   - Looks up which node has the pod
   - Proxies request to kubelet on that node
   ↓
4. API Server → Kubelet:
   - HTTPS POST to https://node-0:10250/exec/...
   - Verifies kubelet's server certificate
   - Kubelet verifies API server's client certificate
   ↓
5. Kubelet:
   - Calls CRI Exec() method
   - containerd finds container
   - Executes command in container namespace
   - Streams I/O back to kubelet
   ↓
6. Kubelet → API Server → kubectl:
   - Streams exec output
   - User sees bash prompt
```

### Example 3: Service Request Flow

```
1. User: curl http://node-0:31834
   ↓
2. Node-0 kernel:
   - Packet hits INPUT chain
   - iptables KUBE-NODEPORTS rule matches
   ↓
3. iptables:
   - DNAT to ClusterIP (e.g., 10.32.0.10:80)
   - Jump to KUBE-SVC-XXX chain
   ↓
4. iptables (load balancing):
   - Randomly selects backend pod
   - DNAT to pod IP (e.g., 10.200.1.5:80)
   ↓
5. Routing:
   - Destination 10.200.1.5 → route via 192.168.56.22
   - Packet sent to node-1
   ↓
6. Node-1:
   - Receives packet
   - Routes to cni0 bridge
   - Delivers to pod network namespace
   ↓
7. Pod:
   - nginx receives request
   - Sends response back (reverse path)
   ↓
8. Response:
   - iptables un-DNATs (connection tracking)
   - Source IP appears as node-0:31834
   - User receives HTTP 200 OK
```

---

## Troubleshooting Journey

### Issue 1: SSH Access to Nodes

**Problem**: Couldn't use ssh-copy-id from jumpbox to nodes

**Root Cause**: Vagrant disables root login by default

**Solution**:
1. Copied vagrant's insecure private key to jumpbox
2. Configured SSH client to disable strict host key checking
3. Enabled root login in sshd_config via provisioning script

**Files Modified**:
- `/root/.ssh/id_rsa` on jumpbox (vagrant private key)
- `/root/.ssh/config` on jumpbox (StrictHostKeyChecking no)
- `/etc/ssh/sshd_config` on all nodes (PermitRootLogin yes)

**Learning**: Vagrant uses a well-known insecure key for initial SSH access

---

### Issue 2: CNI Configuration Error

**Problem**: Pods stuck in `ContainerCreating` state

**Error**:
```
Failed to create pod sandbox: rpc error: code = Unknown desc = failed to setup
network for sandbox: plugin type="bridge" name="bridge" failed (add):
invalid CIDR address: SUBNET
```

**Root Cause**: CNI bridge config had literal "SUBNET" placeholder instead of actual pod CIDR

**Solution**: Updated `/etc/cni/net.d/10-bridge.conf` with correct subnets
- node-0: `10.200.0.0/24`
- node-1: `10.200.1.0/24`

**Commands**:
```bash
# On node-0
cat > /etc/cni/net.d/10-bridge.conf << EOF
{
  "cniVersion": "1.0.0",
  "name": "bridge",
  "type": "bridge",
  "bridge": "cni0",
  "isGateway": true,
  "ipMasq": true,
  "ipam": {
    "type": "host-local",
    "ranges": [[{"subnet": "10.200.0.0/24"}]],
    "routes": [{"dst": "0.0.0.0/0"}]
  }
}
EOF

systemctl restart containerd kubelet
```

**Learning**: Template variables must be replaced with actual values before deployment

---

### Issue 3: Scheduler TLS Certificate Verification

**Problem**: Scheduler couldn't connect to API server

**Error**:
```
tls: failed to verify certificate: x509: certificate signed by unknown authority
(possibly because of "crypto/rsa: verification error" while trying to verify
candidate authority certificate "CA")
```

**Root Cause**: Kubeconfig had stale or improperly embedded CA certificate

**Solution**: Regenerated kubeconfig files for scheduler and controller-manager

**Commands**:
```bash
cd /root/kubernetes-the-hard-way

# Regenerate scheduler kubeconfig
kubectl config set-cluster kubernetes-the-hard-way \
  --certificate-authority=ca.crt \
  --embed-certs=true \
  --server=https://127.0.0.1:6443 \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-credentials system:kube-scheduler \
  --client-certificate=kube-scheduler.crt \
  --client-key=kube-scheduler.key \
  --embed-certs=true \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config set-context default \
  --cluster=kubernetes-the-hard-way \
  --user=system:kube-scheduler \
  --kubeconfig=kube-scheduler.kubeconfig

kubectl config use-context default \
  --kubeconfig=kube-scheduler.kubeconfig

# Copy to server and restart
scp kube-scheduler.kubeconfig root@server:/var/lib/kubernetes/
ssh root@server "systemctl restart kube-scheduler"
```

**Learning**: Always verify CA certificate is properly embedded in kubeconfig (`--embed-certs=true`)

---

### Issue 4: kubectl exec TLS Verification

**Problem**: `kubectl exec` failed with TLS error

**Error**:
```
error: Internal error occurred: error sending request:
Post "https://node-0:10250/exec/...": tls: failed to verify certificate:
x509: certificate signed by unknown authority
```

**Root Cause**: Kubelet certificates missing node IP addresses in Subject Alternative Names (SANs)

**Original Certificate**:
```
Subject Alternative Name: DNS:node-0, IP Address:127.0.0.1
```

**Problem**: API server connects to `node-0` which resolves to `192.168.56.21`, but certificate only has `127.0.0.1`

**Solution**:
1. Updated `ca.conf` to include node IPs in SANs
2. Regenerated kubelet certificates
3. Copied new certificates to nodes
4. Restarted kubelet and API server

**Updated ca.conf**:
```ini
[node-0_req_extensions]
subjectAltName = DNS:node-0, DNS:node-0.kubernetes.local, IP:127.0.0.1, IP:192.168.56.21
```

**Commands**:
```bash
# Update ca.conf
sed -i "s/subjectAltName.*DNS:node-0.*/subjectAltName = DNS:node-0, DNS:node-0.kubernetes.local, IP:127.0.0.1, IP:192.168.56.21/" ca.conf

# Regenerate certificate
openssl req -new -key node-0.key -out node-0.csr -config ca.conf -section node-0
openssl x509 -req -days 3650 -in node-0.csr -copy_extensions copyall \
  -CA ca.crt -CAkey ca.key -CAcreateserial -out node-0.crt

# Verify SANs
openssl x509 -in node-0.crt -text -noout | grep -A 2 "Subject Alternative Name"

# Deploy
scp node-0.crt node-0.key root@node-0:/var/lib/kubelet/kubelet.crt
scp node-0.key root@node-0:/var/lib/kubelet/kubelet.key
ssh root@node-0 "systemctl restart kubelet"
ssh root@server "systemctl restart kube-apiserver"
```

**Learning**:
- Certificates must include all DNS names and IP addresses the service will be accessed by
- Use `openssl x509 -text -noout` to verify certificate contents
- Both server and client components need certificates with correct SANs

---

## Key Learnings

### 1. Kubernetes is Declarative, Not Imperative

Users declare desired state, controllers make it happen:
```yaml
# User declares
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 3

# Controllers reconcile until reality matches
```

### 2. Everything is an API Object

Pods, Services, Deployments - all stored in etcd as structured data:
```
/registry/deployments/default/nginx
/registry/pods/default/nginx-xxx
/registry/services/default/nginx
```

### 3. Watch is More Efficient Than Poll

Components use watch API to get real-time updates:
```go
// Instead of polling
for {
  pods := getPods()
  sleep(5)
}

// Use watch
watcher := watchPods()
for event := range watcher {
  handleEvent(event)
}
```

### 4. Reconciliation Loops Are Everywhere

Every controller follows the same pattern:
```
while true:
  desired = getDesiredState()
  actual = getActualState()
  if desired != actual:
    reconcile()
```

### 5. Security is Multi-Layered

- **Authentication**: Who are you? (TLS client certs)
- **Authorization**: What can you do? (RBAC)
- **Admission**: Is this request valid? (Admission controllers)
- **Encryption**: Protect data at rest (etcd encryption)

### 6. Networking is Complex But Logical

- **Pod networking**: CNI plugins create isolated network namespaces
- **Service networking**: kube-proxy translates virtual IPs to pod IPs
- **Cross-node**: Requires routing between pod CIDRs

### 7. Certificates Are Critical

Common certificate issues:
- ❌ Missing IP in SANs
- ❌ Expired certificates
- ❌ Wrong CA in kubeconfig
- ❌ Missing extended key usage

### 8. Debugging is Systematic

1. Check component logs: `journalctl -u <service>`
2. Verify connectivity: `curl -k https://...`
3. Check certificates: `openssl x509 -in cert.crt -text -noout`
4. Verify configs: `cat /etc/systemd/system/service.service`
5. Test network: `ping`, `curl`, `ip route`

### 9. Everything Talks to the API Server

```
                 API Server
                     │
        ┌────────────┼────────────┐
        │            │            │
   Scheduler    Controller    Kubelet
                Manager
```

Only API server talks to etcd. Everything else talks to API server.

### 10. Kubernetes is Just Linux

Under the hood:
- Containers = Linux namespaces + cgroups
- Networking = veth pairs + bridges + iptables
- Storage = mount points + volumes
- Security = capabilities + seccomp + AppArmor

---

## Hands-On Exercises

### Exercise 1: Explore etcd Data

**Objective**: Understand how Kubernetes objects are stored in etcd

**Tasks**:
1. List all keys in etcd:
```bash
ssh root@server
ETCDCTL_API=3 etcdctl get / --prefix --keys-only \
  --endpoints=http://127.0.0.1:2379 | head -20
```

2. View a pod object in etcd:
```bash
etcdctl get /registry/pods/default/<pod-name> \
  --endpoints=http://127.0.0.1:2379 --print-value-only
```

3. Create a ConfigMap and find it in etcd:
```bash
kubectl create configmap test-config --from-literal=foo=bar
etcdctl get /registry/configmaps/default/test-config \
  --endpoints=http://127.0.0.1:2379 | hexdump -C
```

4. Verify secret encryption:
```bash
kubectl create secret generic test-secret --from-literal=password=secret123
etcdctl get /registry/secrets/default/test-secret \
  --endpoints=http://127.0.0.1:2379 | hexdump -C
# Look for k8s:enc:aescbc:v1:key1 prefix
```

**Questions to Answer**:
- What encoding is used for non-encrypted data?
- Can you find the literal value "bar" in the ConfigMap data?
- Can you find "secret123" in the secret data? Why or why not?

---

### Exercise 2: Certificate Chain Verification

**Objective**: Understand PKI certificate verification

**Tasks**:
1. Examine the CA certificate:
```bash
ssh root@server
openssl x509 -in /var/lib/kubernetes/ca.crt -text -noout
```

2. Verify a component certificate is signed by CA:
```bash
openssl verify -CAfile /var/lib/kubernetes/ca.crt \
  /var/lib/kubernetes/kube-api-server.crt
```

3. Check API server certificate SANs:
```bash
openssl x509 -in /var/lib/kubernetes/kube-api-server.crt -text -noout | \
  grep -A 10 "Subject Alternative Name"
```

4. Manually verify certificate signature (advanced):
```bash
# Extract signature
openssl x509 -in /var/lib/kubernetes/kube-api-server.crt -noout -text

# Try verifying with wrong CA (should fail)
ssh root@node-0
openssl verify -CAfile /var/lib/kubelet/ca.crt \
  /var/lib/kubernetes/kube-api-server.crt
```

**Questions to Answer**:
- What algorithm is used for signing? (RSA, ECDSA?)
- How long are the certificates valid?
- What happens if you try to verify with the wrong CA?

---

### Exercise 3: Watch API Server Events

**Objective**: See real-time API events as they happen

**Tasks**:
1. Watch pod events in real-time:
```bash
kubectl get pods --watch
```

2. In another terminal, create/delete pods:
```bash
kubectl run watch-test --image=nginx
kubectl delete pod watch-test
```

3. Watch all events:
```bash
kubectl get events --watch
```

4. Use curl to watch API directly:
```bash
# Get token
TOKEN=$(kubectl config view --raw -o jsonpath='{.users[0].user.client-certificate-data}')

# Watch pods API
kubectl proxy &
curl http://127.0.0.1:8001/api/v1/namespaces/default/pods?watch=true
```

**Questions to Answer**:
- What types of events do you see?
- How quickly do events propagate?
- What's the difference between `kubectl get --watch` and `kubectl get events`?

---

### Exercise 4: Trace a Request Through the System

**Objective**: Follow a kubectl command through all components

**Tasks**:
1. Enable audit logging on API server (optional, advanced)

2. Create a deployment and watch logs:
```bash
# Terminal 1: Watch API server logs
ssh root@server
journalctl -u kube-apiserver -f

# Terminal 2: Watch scheduler logs
journalctl -u kube-scheduler -f

# Terminal 3: Watch kubelet logs
ssh root@node-0
journalctl -u kubelet -f

# Terminal 4: Create deployment
kubectl create deployment trace-test --image=nginx --replicas=2
```

3. Trace what happens:
- API server receives request
- Deployment controller creates ReplicaSet
- ReplicaSet controller creates Pods
- Scheduler assigns pods to nodes
- Kubelet pulls image and starts containers

**Questions to Answer**:
- Which component created the ReplicaSet?
- How long did scheduling take?
- What order did the logs appear in?

---

### Exercise 5: Network Packet Tracing

**Objective**: Understand pod networking at the packet level

**Tasks**:
1. Create two pods on different nodes:
```bash
kubectl run pod-a --image=nicolaka/netshoot -- sleep 3600
kubectl run pod-b --image=nicolaka/netshoot -- sleep 3600

# Check which nodes they're on
kubectl get pods -o wide
```

2. Get pod IPs:
```bash
POD_A_IP=$(kubectl get pod pod-a -o jsonpath='{.status.podIP}')
POD_B_IP=$(kubectl get pod pod-b -o jsonpath='{.status.podIP}')
```

3. Trace network path:
```bash
# From pod-a, trace route to pod-b
kubectl exec pod-a -- traceroute $POD_B_IP

# Check routing table in pod
kubectl exec pod-a -- ip route

# Check routing on node
ssh root@node-0 "ip route | grep 10.200"
```

4. Capture packets (advanced):
```bash
# On node-0, capture traffic
ssh root@node-0
tcpdump -i cni0 -n icmp

# From pod-a, ping pod-b
kubectl exec pod-a -- ping -c 3 $POD_B_IP
```

**Questions to Answer**:
- What's the default gateway in the pod?
- How many hops between pods on different nodes?
- What interface does traffic go through on the node?

---

### Exercise 6: Service Discovery Deep Dive

**Objective**: Understand how services map to pods

**Tasks**:
1. Create a service:
```bash
kubectl expose deployment nginx --port=80 --type=ClusterIP
kubectl get svc nginx -o wide
```

2. Check endpoints:
```bash
kubectl get endpoints nginx -o yaml
```

3. Examine iptables rules:
```bash
ssh root@node-0
iptables-save | grep nginx
```

4. Test service from pod:
```bash
kubectl run test-pod --image=nicolaka/netshoot -- sleep 3600
kubectl exec test-pod -- nslookup nginx
kubectl exec test-pod -- curl http://nginx
```

5. Watch what happens when scaling:
```bash
# Terminal 1: Watch endpoints
kubectl get endpoints nginx --watch

# Terminal 2: Scale deployment
kubectl scale deployment nginx --replicas=5
```

**Questions to Answer**:
- How does DNS resolve the service name?
- What's the difference between Service IP and Pod IPs?
- How does iptables route traffic to pods?

---

### Exercise 7: Simulate Component Failures

**Objective**: Understand system resilience and failure modes

**Tasks**:
1. Stop the scheduler:
```bash
ssh root@server "systemctl stop kube-scheduler"
```

2. Try creating a pod:
```bash
kubectl run failure-test --image=nginx
kubectl get pods
```

3. Observe the pod is stuck in Pending state:
```bash
kubectl describe pod failure-test
# Should show: "No nodes available to schedule pods"
```

4. Restart scheduler:
```bash
ssh root@server "systemctl start kube-scheduler"
kubectl get pods --watch
# Pod should transition to Running
```

5. Try other failure scenarios:
```bash
# Stop kubelet on node-0
ssh root@node-0 "systemctl stop kubelet"
kubectl get nodes --watch
# node-0 should become NotReady after ~40 seconds

# Stop controller-manager
ssh root@server "systemctl stop kube-controller-manager"
kubectl delete pod nginx-xxx
# ReplicaSet won't create replacement pod

# Restart everything
ssh root@server "systemctl start kube-controller-manager"
ssh root@node-0 "systemctl start kubelet"
```

**Questions to Answer**:
- What happens to running pods when kubelet stops?
- How long before a node is marked NotReady?
- Can you delete pods when scheduler is down?
- What breaks when controller-manager is down?

---

### Exercise 8: Manual Pod Scheduling

**Objective**: Understand scheduler's job by doing it manually

**Tasks**:
1. Create a pod without scheduler (specify nodeName):
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: manual-schedule
spec:
  nodeName: node-0
  containers:
  - name: nginx
    image: nginx
EOF
```

2. Verify pod runs even if scheduler is stopped:
```bash
ssh root@server "systemctl stop kube-scheduler"
kubectl get pods -o wide
# manual-schedule should be Running on node-0
ssh root@server "systemctl start kube-scheduler"
```

3. Create pod that can't be scheduled:
```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: impossible-pod
spec:
  containers:
  - name: nginx
    image: nginx
    resources:
      requests:
        memory: "1Ti"
        cpu: "1000"
EOF

kubectl describe pod impossible-pod
# Should show: "Insufficient memory" or "Insufficient cpu"
```

**Questions to Answer**:
- What's the difference between `nodeName` and `nodeSelector`?
- Can scheduler override a manually set `nodeName`?
- What happens if you set `nodeName` to a non-existent node?

---

### Exercise 9: RBAC and Authorization

**Objective**: Understand Role-Based Access Control

**Tasks**:
1. Create a new namespace:
```bash
kubectl create namespace rbac-test
```

2. Create a ServiceAccount:
```bash
kubectl create serviceaccount pod-reader -n rbac-test
```

3. Create a Role that can only read pods:
```bash
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: rbac-test
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
EOF
```

4. Bind the role to the service account:
```bash
kubectl create rolebinding pod-reader-binding \
  --role=pod-reader \
  --serviceaccount=rbac-test:pod-reader \
  -n rbac-test
```

5. Test permissions:
```bash
# Try to read pods (should work)
kubectl --as=system:serviceaccount:rbac-test:pod-reader \
  get pods -n rbac-test

# Try to create pods (should fail)
kubectl --as=system:serviceaccount:rbac-test:pod-reader \
  run test --image=nginx -n rbac-test
```

**Questions to Answer**:
- What's the difference between Role and ClusterRole?
- What's the default service account in a namespace?
- How does the admin user have full permissions?

---

### Exercise 10: Build Your Own Controller

**Objective**: Understand the controller pattern by building one

**Tasks**:
1. Create a simple bash controller that watches for pods with label `auto-delete=true` and deletes them after 60 seconds:

```bash
cat > /root/pod-controller.sh << 'EOF'
#!/bin/bash

echo "Starting pod auto-delete controller..."

while true; do
  # Get pods with auto-delete=true label
  kubectl get pods -A -l auto-delete=true -o json | \
    jq -r '.items[] |
      select(.metadata.creationTimestamp) |
      "\(.metadata.namespace) \(.metadata.name) \(.metadata.creationTimestamp)"' | \
    while read namespace name created; do
      # Calculate age in seconds
      created_epoch=$(date -d "$created" +%s)
      now_epoch=$(date +%s)
      age=$((now_epoch - created_epoch))

      if [ $age -gt 60 ]; then
        echo "Deleting pod $namespace/$name (age: ${age}s)"
        kubectl delete pod -n $namespace $name
      else
        echo "Pod $namespace/$name is ${age}s old, will delete in $((60-age))s"
      fi
    done

  sleep 10
done
EOF

chmod +x /root/pod-controller.sh
```

2. Test the controller:
```bash
# Terminal 1: Run controller
/root/pod-controller.sh

# Terminal 2: Create test pod
kubectl run auto-delete-test --image=nginx -l auto-delete=true

# Watch it get deleted after 60 seconds
kubectl get pods --watch
```

3. Make it more sophisticated:
- Add support for custom TTL annotation
- Watch API instead of polling
- Handle errors gracefully

**Questions to Answer**:
- What's the difference between polling and watching?
- How do real controllers handle errors?
- What happens if two controllers try to modify the same resource?

---

### Exercise 11: Debug a Broken Cluster

**Objective**: Practice troubleshooting skills

**Tasks**:
1. Break the cluster in various ways (WARNING: Only do this on lab cluster!):

```bash
# Scenario 1: Corrupt etcd data
ssh root@server
systemctl stop kube-apiserver
rm -rf /var/lib/etcd/member
systemctl start kube-apiserver
# API server won't start because etcd is broken

# Fix: Restore from backup (or rebuild etcd)
systemctl stop kube-apiserver
rm -rf /var/lib/etcd
systemctl restart etcd
systemctl start kube-apiserver
```

```bash
# Scenario 2: Wrong CA certificate
ssh root@node-0
# Backup original
cp /var/lib/kubelet/ca.crt /var/lib/kubelet/ca.crt.backup
# Use wrong CA
echo "wrong CA" > /var/lib/kubelet/ca.crt
systemctl restart kubelet

# Observe node becomes NotReady
kubectl get nodes

# Fix
cp /var/lib/kubelet/ca.crt.backup /var/lib/kubelet/ca.crt
systemctl restart kubelet
```

```bash
# Scenario 3: Remove CNI plugins
ssh root@node-0
mv /opt/cni/bin /opt/cni/bin.backup
# Try creating pod - will fail with CNI error

# Fix
mv /opt/cni/bin.backup /opt/cni/bin
```

2. Practice debugging:
- Check logs: `journalctl -u <service> -n 50`
- Check status: `systemctl status <service>`
- Test connectivity: `curl -k https://...`
- Verify certificates: `openssl verify ...`

**Questions to Answer**:
- What's the first thing to check when pods won't start?
- How do you know if the API server is healthy?
- Where would you look if nodes are becoming NotReady?

---

### Exercise 12: Performance Testing

**Objective**: Understand cluster capacity and limits

**Tasks**:
1. Deploy many pods:
```bash
kubectl create deployment load-test --image=nginx --replicas=100
kubectl get pods --watch
```

2. Monitor resource usage:
```bash
# On nodes
ssh root@node-0
htop

# Check kubelet resource usage
ps aux | grep kubelet

# Check container resource usage
crictl stats
```

3. Test API server performance:
```bash
# Time API requests
time kubectl get pods
time kubectl get nodes

# Concurrent requests
for i in {1..10}; do
  kubectl get pods &
done
wait
```

4. Check etcd performance:
```bash
ssh root@server
etcdctl check perf --endpoints=http://127.0.0.1:2379
```

**Questions to Answer**:
- How many pods can your cluster handle?
- What's the bottleneck (CPU, memory, network)?
- How fast can the API server respond to requests?
- What's the latency for pod creation?

---

## Additional Resources

### Essential Documentation
- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
- [Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Service Networking](https://kubernetes.io/docs/concepts/services-networking/)

### Deep Dive Articles
- [How Kubernetes Works](https://blog.sensu.io/how-kubernetes-works)
- [Kubernetes Networking Guide](https://www.tigera.io/learn/guides/kubernetes-networking/)
- [Understanding Kubernetes Authentication](https://thenewstack.io/kubernetes-authentication-and-authorization/)

### Tools for Exploration
- `kubectl` - Kubernetes CLI
- `etcdctl` - etcd CLI
- `crictl` - Container Runtime CLI
- `openssl` - Certificate inspection
- `tcpdump` - Network packet capture
- `iptables-save` - View iptables rules

### Books
- "Kubernetes in Action" by Marko Lukša
- "The Kubernetes Book" by Nigel Poulton
- "Programming Kubernetes" by Michael Hausenblas & Stefan Schimanski

---

## Conclusion

You've built a complete Kubernetes cluster from scratch and gained deep understanding of:

✅ **Architecture**: Control plane and worker node components
✅ **Security**: PKI, mTLS, certificate management
✅ **Networking**: Pod networking, CNI, service routing
✅ **Storage**: etcd, encryption at rest
✅ **Operations**: Troubleshooting, debugging, system tracing

**Next Steps**:
1. Complete the hands-on exercises above
2. Try deploying a real application (e.g., WordPress with MySQL)
3. Set up monitoring (Prometheus, Grafana)
4. Implement high availability (multiple control plane nodes)
5. Explore advanced topics (StatefulSets, DaemonSets, Jobs)

Keep exploring, and remember: Kubernetes is complex, but each component has a clear, focused responsibility. Understanding these fundamentals will make you a much more effective Kubernetes operator and developer.

**Happy learning!** 🚀
