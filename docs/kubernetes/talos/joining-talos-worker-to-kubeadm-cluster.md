# Network configuration (adjust as needed)

To join a Talos worker node to a kubeadm-based Kubernetes control plane, follow these steps:

### 1. **Retrieve Information from the kubeadm Control Plane**
   - **CA Certificate**:  
     Copy the cluster's CA certificate from the control plane node:
     ```bash
     cat /etc/kubernetes/pki/ca.crt
     ```
     Encode it in base64 (optional, depending on your configuration):
     ```bash
     base64 -w0 /etc/kubernetes/pki/ca.crt
     ```

   - **Bootstrap Token**:  
     Create a new token if one doesn’t exist:
     ```bash
     kubeadm token create --print-join-command
     ```
     The token will be in the format `<token-id>.<token-secret>`.

### 2. **Configure the Talos Worker Node**
   Create a Talos machine configuration (`worker.yaml`) for the worker node:
   ```yaml
   version: v1alpha1
   machine:
     type: worker
     # Network configuration (adjust as needed)
     network:
       interfaces:
         - interface: eth0
           dhcp: true
   kubernetes:
     # Point to the kubeadm control plane API server
     apiServerEndpoints:
       - https://<kubeadm-control-plane-ip>:6443
     # Embed the kubeadm cluster's CA certificate
     cluster:
       ca: |
         -----BEGIN CERTIFICATE-----
         <base64-encoded-content-of-kubeadm-ca.crt>
         -----END CERTIFICATE-----
     # Provide the bootstrap token
     bootstrapToken: "<token-id>.<token-secret>"
   ```

   Replace:
   - `<kubeadm-control-plane-ip>`: IP of your kubeadm control plane.
   - `<base64-encoded-content-of-kubeadm-ca.crt>`: Contents of `ca.crt` (base64-encoded if required).
   - `<token-id>.<token-secret>`: Token from `kubeadm token create`.

### 3. **Apply the Configuration to Talos**
   Use `talosctl` to apply the configuration to the worker node:
   ```bash
   talosctl apply-config -n <worker-node-ip> -f worker.yaml
   ```

### 4. **Approve the CSR on the Control Plane**
   After the Talos node boots, check pending Certificate Signing Requests (CSRs):
   ```bash
   kubectl get csr
   ```
   Approve the CSR for the new node:
   ```bash
   kubectl certificate approve <csr-name>
   ```

### 5. **Verify Node Joining**
   Check if the node appears in the cluster:
   ```bash
   kubectl get nodes
   ```

---

### Key Notes:
- **Network Connectivity**: Ensure the Talos worker can reach the kubeadm control plane on port `6443`.
- **Token Permissions**: The bootstrap token must have permissions to request certificates (default in kubeadm).
- **Talos Version**: Ensure your Talos version is compatible with the Kubernetes version of the kubeadm cluster.

If issues arise, check the kubelet logs on the Talos node:
```bash
talosctl logs -n <worker-node-ip> kubelet
```

![Pasted image 20250516121422](../../assets/pasted-image-20250516121422.png)
