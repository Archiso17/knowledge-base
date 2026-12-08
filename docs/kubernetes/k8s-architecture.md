# K8s Architecture

---

### 🌉 **The Port (Control Plane)**
The port is the "brain" that manages all operations. Its components include:

1. **Port Authority (API Server)**  
   - The main communication hub. Everyone (ships, dockworkers) reports here.  
   - Approves cargo manifests, assigns tasks, and tracks progress.

2. **Shipping Ledger (etcd)**  
   - A giant record book storing all port activities, cargo details, and ship schedules.  
   - If the ledger burns down, the port goes chaotic! 🔥

3. **Dock Assigner (Scheduler)**  
   - Decides which dock (worker node) a ship should use based on cargo size, dock capacity, etc.  
   - Example: "Ship A, go to Dock 3 for unloading!"

4. **Traffic Control (Controller Manager)**  
   - Ensures the port runs smoothly.  
   - Watches for issues like "Cargo Container 5 sank!" and orders replacements.

---

### 🚢 **The Ships (Worker Nodes)**  
Ships carry cargo to their destinations. Each ship has:

1. **Captain (Kubelet)**  
   - Takes orders from the Port Authority.  
   - Manages cargo (pods) on their ship. Reports back if something’s wrong.

2. **Crew (kube-Proxy)**  
   - Handles networking. Directs traffic so cargo reaches the right destination.  
   - Example: "Send all coffee beans to Warehouse B!"

3. **Cargo Containers (Pods)**  
   - Boxes holding goods (containers). Each pod has a unique label (IP address).  
   - Example: One pod = 1 box of apples + 1 box of tracking sensors.

---

### 🗺️ **Supporting Roles**
- **Lighthouse (Service)**  
  - Guides ships to cargo. Even if a pod sinks, the lighthouse redirects traffic to backups.  
  - Example: "Need bananas? Follow this light to Pod 7!"

- **Harbormaster (Ingress)**  
  - Manages external access to the port. Decides which ships can dock from the open sea.  
  - Example: "Only VIP ships can unload at Dock 1!"

- **Storage Compartments (Volumes)**  
  - Persistent storage on ships. Survives even if cargo is thrown overboard. 💾

- **Blueprints (ConfigMaps/Secrets)**  
  - Instructions stored in the captain’s cabin. Secrets are locked in a safe! 🔒

---

### 🌍 **Big Picture**  
- **Deployments** = Shipping routes and schedules.  
  - Ensures 10 cargo pods of "coffee beans" are always sailing.  
- **Namespaces** = Different shipping companies sharing the port.  

---

### 📜 **Summary Diagram**  
```
[ PORT (Control Plane) ]  
│  
├── Port Authority (API Server)  
├── Shipping Ledger (etcd)  
├── Dock Assigner (Scheduler)  
└── Traffic Control (Controller Manager)  

[ SHIPS (Worker Nodes) ]  
│  
├── Captain (Kubelet)  
├── Crew (kube-Proxy)  
└── Cargo Containers (Pods → Containers)  

[ SUPPORT ]  
│  
├── Lighthouse (Service)  
├── Harbormaster (Ingress)  
└── Storage Compartments (Volumes)  
```

Kubernetes is like a well-organized port ensuring cargo (apps) sails smoothly, scales during storms, and recovers from pirate attacks (failures)! 🏴‍☠️⚓

-------------

Control plane componets:

etcd: 
1. cluster state Storage:
	1. stores cluster data:(pod definitions,node status,secrets,configmaps,deployments)
	2. act as the source of truth for the clusters current and desired state.
2. HA & consistency:
	1. raft consensus Algo to ensure data consistency across multiple etc nodes in ha setups.
3. so every communication happens from the kube-api-server 
	1. eg. when a user run any command using kubectl 
	2. eg; when a deployment is created, the api server writes the desired state to etcd.
	3.
