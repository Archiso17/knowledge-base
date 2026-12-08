# Example: Route traffic for the service CIDR (10.96.0.0/12) via eth1's gateway

This note in the Kubernetes documentation is addressing a common issue when setting up a Kubernetes cluster with `kubeadm` on a machine with **multiple network interfaces** (e.g., multiple NICs, virtual adapters, or VPNs). Here's what it means and why it matters:

---

### **Problem Scenario**
- If your machine has **multiple network adapters** (e.g., `eth0`, `eth1`, `wlan0`, etc.), each with its own IP address and routing rules, Kubernetes components (like the API server, kubelet, or etcd) might bind to an IP address that is **not reachable via the default network route**.
- Kubernetes relies on all nodes and components communicating over the correct network interface. If traffic for the Kubernetes cluster (e.g., pod CIDR, service CIDR, or control-plane endpoints) is routed through the wrong adapter, the cluster will fail to initialize or nodes won’t join properly.

---

### **What the Documentation is Warning About**
1. **Default Route Issues**:
   - The "default route" is the path traffic takes when no specific route is defined (usually via `eth0` or the primary NIC).
   - If your Kubernetes components (e.g., the API server) are bound to an IP on a **non-default adapter** (e.g., `eth1`), other nodes or components might try to communicate via the default route (`eth0`), leading to unreachable errors.

2. **Cluster Addresses**:
   - Kubernetes uses specific IP ranges for:
     - Pods (pod CIDR, e.g., `10.244.0.0/16`),
     - Services (service CIDR, e.g., `10.96.0.0/12`),
     - The API server (e.g., the control-plane node’s IP).
   - If these addresses are not routed through the correct adapter, cluster communication breaks.

---

### **How to Fix It**
You need to ensure traffic destined for Kubernetes cluster addresses uses the correct network adapter. Here’s how:

#### 1. **Identify Your Network Adapters**
   ```bash
   ip addr       # List all interfaces and their IPs
   ip route      # Check the default route (look for "default via ...")
   ```

#### 2. **Check Where Kubernetes is Binding**
   - By default, `kubeadm` binds the API server to the IP of the default interface.
   - If your control-plane node has multiple IPs, explicitly specify the correct one during `kubeadm init`:
     ```bash
     kubeadm init --apiserver-advertise-address=<CORRECT_IP>  # e.g., 192.168.1.10 (eth1)
     ```

#### 3. **Add Static Routes (If Needed)**
   If Kubernetes addresses are on a non-default interface, add a route to force traffic for those IP ranges through the correct adapter:
   ```bash
   # Example: Route traffic for the service CIDR (10.96.0.0/12) via eth1's gateway
   ip route add 10.96.0.0/12 via <GATEWAY_IP_FOR_ETH1> dev eth1
   ```
   - Replace `<GATEWAY_IP_FOR_ETH1>` with the gateway IP of `eth1` (found via `ip route`).

#### 4. **Make Routes Persistent**
   Static routes added via `ip route` are lost on reboot. To persist them:
   - On Ubuntu/Debian: Edit `/etc/network/interfaces`.
   - On CentOS/RHEL: Create a route file in `/etc/sysconfig/network-scripts/route-eth1`.

---

### **Example Scenario**
- **Machine Setup**:
  - `eth0`: Public IP (`203.0.113.10`), default route.
  - `eth1`: Private IP (`192.168.1.10`), internal cluster network.
- **Problem**:
  - Kubernetes binds to `192.168.1.10`, but worker nodes try to reach it via the default route (`eth0`), which can’t access `eth1`’s network.
- **Solution**:
  - Add a route to ensure traffic for `192.168.1.0/24` (or the pod/service CIDR) goes through `eth1`.

---

### **Why This Matters for kubeadm**
- During `kubeadm init` or `kubeadm join`, nodes must communicate with the API server and other components. If the network routes are misconfigured:
  - `kubelet` fails to register with the control plane.
  - Pods cannot communicate across nodes.
  - The cluster enters a broken state.

---

### **Key Takeaways**
1. Use `--apiserver-advertise-address` in `kubeadm init` to bind the API server to the correct IP.
2. Ensure routes for Kubernetes CIDRs (pod/service networks) use the intended adapter.
3. Always validate network connectivity between nodes **before** running `kubeadm`.

For more details, see the [kubeadm troubleshooting guide](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/troubleshooting-kubeadm/).
