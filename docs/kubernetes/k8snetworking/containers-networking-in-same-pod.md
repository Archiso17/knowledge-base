# Ping the nginx container via localhost

Great question! Containers within **the same pod** share the **same network namespace**, meaning they use the same IP address, port space, and can communicate directly via `localhost`. There's no need for explicit Kubernetes namespaces (like `kube-system`) here—this is a Linux-level network namespace shared by the pod's containers.

---

### **Step-by-Step Example**  
Let’s create a pod with **two containers** to demonstrate this shared network namespace. Below is the YAML:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-network-pod
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
  - name: busybox
    image: busybox
    command: ["/bin/sh", "-c", "tail -f /dev/null"] # Keep the container running
```

---

### **How to Verify the Shared Network Namespace**  
1. **Deploy the pod**:  
   ```bash
   kubectl apply -f shared-network-pod.yaml
   ```

2. **Exec into the `busybox` container**:  
   ```bash
   kubectl exec -it shared-network-pod -c busybox -- /bin/sh
   ```

3. **Check network connectivity between containers**:  
   Inside the `busybox` container, run:
   ```bash
   # Ping the nginx container via localhost
   ping -c 3 localhost

   # Access the nginx web server (port 80) from the busybox container
   wget -qO- localhost:80
   ```
   You’ll see the NGINX welcome page, proving both containers share the same network stack.

4. **Check the network namespace (optional)**:  
   Linux network namespaces are identified by inode numbers. Run this in **both containers**:  
   ```bash
   ls -l /proc/self/ns/net
   ```
   The output will show the same inode number (e.g., `net:[123456]`), confirming they’re in the same network namespace.

---

### **Key Takeaways**  
- **Shared Network Namespace**: Containers in the same pod share:  
  - The same IP address.  
  - The same port range (no port conflicts allowed).  
  - Ability to communicate via `localhost`.  

- **No Kubernetes Namespace Involved**: This is **not** related to Kubernetes namespaces (like `default` or `kube-system`). It’s a Linux kernel-level namespace.  

- **Use Cases**:  
  - Sidecar containers (e.g., log collectors, service meshes like Istio).  
  - Local inter-container communication without Service/ClusterIP.  

---

Let me know if you’d like to explore more advanced networking scenarios! 🚀
