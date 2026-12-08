# K8s Objects

Kubernetes has a variety of built-in objects to manage containerized applications and cluster resources. The exact number of object types can vary by version and included API groups, but **over 50 core objects** exist in modern Kubernetes releases. Below is a categorized list of key objects:

### **Commonly Used Objects**
1. **Workloads**:  
   - `Pod`, `Deployment`, `ReplicaSet`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob`.

2. **Networking**:  
   - `Service`, `Ingress`, `Endpoints`, `NetworkPolicy`.

3. **Storage**:  
   - `PersistentVolume (PV)`, `PersistentVolumeClaim (PVC)`, `StorageClass`.

4. **Configuration**:  
   - `ConfigMap`, `Secret`.

5. **RBAC & Security**:  
   - `ServiceAccount`, `Role`, `RoleBinding`, `ClusterRole`, `ClusterRoleBinding`.

6. **Scaling & Scheduling**:  
   - `HorizontalPodAutoscaler (HPA)`, `VerticalPodAutoscaler (VPA)`.

7. **Cluster Management**:  
   - `Namespace`, `Node`, `ResourceQuota`, `LimitRange`.

---

### **Advanced/System-Level Objects**
- `APIService`, `Lease`, `RuntimeClass`, `CertificateSigningRequest`, `PodDisruptionBudget`, `PriorityClass`, `CustomResourceDefinition (CRD)` (for custom extensions), and more.

---

### **Key Notes**
- **Dynamic Ecosystem**: New objects are added via API extensions (e.g., `IngressClass` in networking).
- **Custom Resources**: Users can define new object types using `CustomResourceDefinition (CRD)`.
- **Deprecations**: Some objects (e.g., `PodSecurityPolicy`) are phased out over time.

For an authoritative list, refer to the [Kubernetes API Reference](https://kubernetes.io/docs/reference/kubernetes-api/). The count grows as Kubernetes evolves, but **~50+ core objects** is a reasonable estimate for recent versions (1.28+).

------------------

Kind : a type of resources

### **Core Kubernetes Kinds (Commonly Used):**

1. **Workloads**:
    
    - `Pod`: Smallest deployable unit (a single instance of a running process).
        
    - `Deployment`: Manages updates and scaling for Pods.
        
    - `ReplicaSet`: Ensures a specified number of Pod replicas are running.
        
    - `StatefulSet`: Manages stateful applications (e.g., databases).
        
    - `DaemonSet`: Runs a Pod on every node in the cluster.
        
    - `Job`: Runs a Pod to completion (e.g., batch jobs).
        
    - `CronJob`: Runs Jobs on a schedule.
        
2. **Services & Networking**:
    
    - `Service`: Exposes Pods internally or externally (ClusterIP, NodePort, LoadBalancer).
        
    - `Ingress`: Manages external HTTP/S traffic routing to Services.
        
    - `Endpoint`: Maps a Service to Pod IPs.
        
    - `NetworkPolicy`: Controls traffic flow between Pods.
        
3. **Config & Storage**:
    
    - `ConfigMap`: Stores configuration data as key-value pairs.
        
    - `Secret`: Stores sensitive data (e.g., passwords, tokens).
        
    - `PersistentVolume (PV)`: Represents physical storage (e.g., disks).
        
    - `PersistentVolumeClaim (PVC)`: Requests storage from a PV.
        
    - `StorageClass`: Defines storage "classes" (e.g., SSD vs HDD).
        
4. **Cluster & Metadata**:
    
    - `Namespace`: Isolates resources (e.g., `myns` in your example).
        
    - `Node`: Represents a worker machine in the cluster.
        
    - `ServiceAccount`: Grants permissions to Pods.
        
    - `ResourceQuota`: Limits resource usage in a Namespace.
        
    - `LimitRange`: Restricts resource limits for Pods/containers.
        
5. **Extensions**:
    
    - `CustomResourceDefinition (CRD)`: Defines custom resources (e.g., `MyApp`).
        
6. **RBAC (Security)**:
    
    - `Role`: Defines permissions within a Namespace.
        
    - `ClusterRole`: Defines cluster-wide permissions.
        
    - `RoleBinding`: Grants a Role to a user/group.
        
    - `ClusterRoleBinding`: Grants a ClusterRole to a user/group.
        

---

### **Example Manifest Snippets:**

1. **Pod**:
    
    yaml
    
    Copy
    
    apiVersion: v1
    kind: Pod
    metadata:
      name: mypod
    
2. **Deployment**:
    
    yaml
    
    Copy
    
    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: mydeploy
    
3. **Service**:
    
    yaml
    
    Copy
    
    apiVersion: v1
    kind: Service
    metadata:
      name: myservice
    

---

### **How to List All Kinds:**

Run this command to see all available resources in your cluster:

bash

Copy

kubectl api-resources

This lists **all `kinds`** (e.g., `Pods`, `Deployments`, `Services`, CRDs) supported by your cluster’s API.

---

### **Key Notes**:

- The `apiVersion` field changes based on the `kind` (e.g., `apps/v1` for Deployments, `v1` for Pods).
    
- New `kinds` can be added via **CustomResourceDefinitions (CRDs)** for advanced use cases (e.g., databases, operators).

------------

pod.yaml
spec.containers : is compulsary field
