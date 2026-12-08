# Control Plane

Let’s break down the Kubernetes control plane components, their internal/external interactions, setup, and operational details. This is a comprehensive guide covering **how they work**, **how they’re configured**, and **how they communicate** with each other, worker nodes, and external systems.

---

### **1. API Server (`kube-apiserver`)**  
**Purpose**:  
- The **central gateway** to the cluster. All communication flows through it.  
- Validates, processes, and persists cluster state changes to **etcd**.  
- Exposes the Kubernetes REST API (used by `kubectl`, cluster components, and external clients).  

**How It Runs**:  
- Typically deployed as a **static Pod** (managed by kubelet) or a **systemd service** (on bare metal).  
- In HA setups, multiple replicas run behind a load balancer.  

**Internal Workflow**:  
1. **Authentication**: Validates client identity (e.g., certificates, tokens).  
2. **Authorization**: Checks permissions via RBAC.  
3. **Admission Control**: Applies policies (e.g., `PodSecurityPolicy`, `ResourceQuota`).  
4. **Data Storage**: Writes validated state changes to **etcd**.  
5. **Watch Mechanism**: Streams real-time updates to components (e.g., Scheduler, Controllers).  

**External Interactions**:  
- **Worker Nodes**:  
  - `kubelet` reports pod statuses and fetches configuration.  
  - `kube-proxy` watches Service/Endpoint changes.  
- **Users/External Clients**: Handles `kubectl` commands and API requests.  

**Setup**:  
- **Flags**:  
  - `--etcd-servers`: Points to etcd cluster endpoints.  
  - `--tls-cert-file`, `--tls-private-key-file`: TLS certificates.  
  - `--authorization-mode=RBAC`: Enables RBAC.  
- **Security**:  
  - Exposes HTTPS on port **6443**.  
  - Uses mutual TLS (mTLS) for communication with etcd.  

---

### **2. etcd**  
**Purpose**:  
- **Distributed key-value store** holding the entire cluster state.  
- Acts as the **single source of truth** for Kubernetes.  

**How It Runs**:  
- Deployed as **static Pods** (managed by kubelet) or standalone processes (e.g., in HA clusters).  
- In HA mode, runs as a **cluster of 3/5/7 nodes** (odd number for Raft quorum).  

**Internal Workflow**:  
- Uses the **Raft consensus algorithm** for leader election and data replication.  
- All writes go through the **leader node**, which replicates data to followers.  
- Supports **snapshots** and **compaction** to manage storage growth.  

**External Interactions**:  
- **Only interacts with the API Server**: No other component talks directly to etcd.  

**Setup**:  
- **Flags**:  
  - `--listen-client-urls`: Client access endpoints (e.g., `https://0.0.0.0:2379`).  
  - `--advertise-client-urls`: URLs advertised to clients (e.g., `https://etcd-node:2379`).  
  - `--cert-file`, `--key-file`: TLS certificates for secure communication.  
- **Backup**:  
  - Use `etcdctl snapshot save` for backups.  
  - Restore with `etcdctl snapshot restore`.  

**Security**:  
- Isolate etcd nodes (firewall rules).  
- Encrypt data at rest and in transit.  

---

### **3. Scheduler (`kube-scheduler`)**  
**Purpose**:  
- Assigns pods to worker nodes based on resource requirements, policies, and constraints.  

**How It Runs**:  
- Deployed as a **static Pod** or **systemd service**.  
- In HA setups, uses **leader election** (only one active instance).  

**Internal Workflow**:  
6. **Watch Unscheduled Pods**: Monitors the API Server for pods with `spec.nodeName=""`.  
7. **Filtering**: Eliminates nodes that don’t meet pod requirements (e.g., resource limits, node affinity).  
8. **Scoring**: Ranks nodes (e.g., least allocated resources, balanced load).  
9. **Bind**: Updates the pod’s `nodeName` via the API Server (→ etcd).  

**External Interactions**:  
- **Worker Nodes**: Indirectly via the API Server (kubelet pulls pod assignments).  

**Setup**:  
- **Flags**:  
  - `--kubeconfig`: Path to API Server credentials.  
  - `--leader-elect=true`: Enables HA leader election.  
- **Custom Schedulers**: Can run alongside the default scheduler.  

---

### **4. Controller Manager (`kube-controller-manager`)**  
**Purpose**:  
- Runs **control loops** that reconcile the cluster’s actual state with the desired state (e.g., ensuring replicas match a Deployment’s `replicas` field).  

**Key Controllers**:  
- **Node Controller**: Monitors node status (e.g., heartbeat timeouts).  
- **ReplicaSet Controller**: Ensures the correct number of pod replicas.  
- **Deployment Controller**: Manages rolling updates and rollbacks.  
- **Endpoint Controller**: Populates Endpoints objects for Services.  
- **ServiceAccount Controller**: Manages default ServiceAccounts.  

**How It Runs**:  
- Deployed as a **static Pod** or **systemd service**.  
- Uses **leader election** in HA mode (only one active instance).  

**Internal Workflow**:  
10. **Watch Resources**: Monitors API Server for changes (e.g., new Deployments).  
11. **Reconcile**: Compares actual state (e.g., current pods) with desired state (e.g., `replicas: 3`).  
12. **Adjust State**: Creates/deletes pods via the API Server.  

**External Interactions**:  
- **Cloud Providers**: If integrated, interacts with cloud APIs (e.g., AWS/GCP) via the **Cloud Controller Manager**.  

**Setup**:  
- **Flags**:  
  - `--kubeconfig`: API Server credentials.  
  - `--cluster-cidr`: For pod network configuration.  
  - `--allocate-node-cidrs=true`: Allocates CIDRs to nodes (if using cloud provider).  

---

### **5. Cloud Controller Manager (`cloud-controller-manager`)**  
**Purpose**:  
- Handles **cloud-specific logic** (e.g., creating load balancers, storage volumes).  
- Decouples Kubernetes from cloud provider APIs.  

**Key Controllers**:  
- **Node Controller**: Updates nodes with cloud metadata (e.g., region, instance type).  
- **Route Controller**: Configures cloud network routes.  
- **Service Controller**: Manages cloud load balancers.  

**How It Runs**:  
- Runs as a **separate binary** (e.g., `aws-cloud-controller-manager`).  
- Often deployed as a **DaemonSet** or static Pod.  

**External Interactions**:  
- **Cloud APIs**: Directly calls AWS EC2, GCP Compute Engine, etc.  

**Setup**:  
- **Flags**:  
  - `--cloud-provider=aws`: Specifies the cloud provider.  
  - `--cluster-name`: Identifies the cluster in cloud APIs.  

---

### **Worker Node Components**  
#### **1. Kubelet**  
**Purpose**:  
- Manages pods and containers on a node.  

**Interactions**:  
- **Control Plane**: Polls the API Server for pod assignments.  
- **Container Runtime**: Starts/stops containers (e.g., Docker, containerd).  

**Setup**:  
- Runs as a **systemd service**.  
- **Flags**:  
  - `--kubeconfig`: API Server credentials.  
  - `--pod-infra-container-image`: Specifies the pause container image.  

#### **2. Kube-proxy**  
**Purpose**:  
- Maintains network rules (iptables/IPVS) to route traffic to pods.  

**Interactions**:  
- **Control Plane**: Watches Services/Endpoints via the API Server.  

**Setup**:  
- Runs as a **DaemonSet** or systemd service.  

---

### **Component Communication Flow**  
13. **User creates a Deployment**:  
   - `kubectl` sends request → **API Server** → **etcd**.  
14. **Deployment Controller detects change**:  
   - Creates ReplicaSet → **API Server** → **etcd**.  
15. **ReplicaSet Controller creates pods**:  
   - Pods marked as unscheduled → **Scheduler** assigns nodes → **API Server** → **etcd**.  
16. **Kubelet on assigned node**:  
   - Pulls pod definition → starts containers → reports status → **API Server** → **etcd**.  
17. **kube-proxy**:  
   - Updates iptables rules for Services/Endpoints.  

---

### **Key Setup Considerations**  
18. **High Availability (HA)**:  
   - **etcd**: 3/5-node cluster with Raft.  
   - **API Server**: Multiple replicas behind a load balancer.  
   - **Scheduler/Controller Manager**: Leader election.  
19. **Security**:  
   - **TLS**: Encrypt all traffic (API Server ↔ etcd, API Server ↔ components).  
   - **RBAC**: Restrict access to API resources.  
   - **Network Policies**: Isolate control plane nodes.  
20. **Performance**:  
   - Use **SSDs** for etcd (low-latency disk I/O).  
   - Monitor API Server rate limits (`--max-requests-inflight`).  

---

### **Troubleshooting Tips**  
- **API Server**: Check logs for authentication/authorization errors.  
- **etcd**: Monitor `etcdctl endpoint health` and leader status.  
- **Scheduler**: Use `kubectl describe pod` to see scheduling events.  
- **Controller Manager**: Look for reconciliation loops in logs.  

---

### **Summary**  
The Kubernetes control plane is a **distributed system** where:  
- **etcd** is the source of truth.  
- **API Server** is the central hub for all communication.  
- **Scheduler** and **Controllers** reconcile state.  
- **Worker Nodes** execute workloads via kubelet and kube-proxy.  

Understanding these interactions and configurations is critical for deploying, scaling, and troubleshooting Kubernetes clusters.
