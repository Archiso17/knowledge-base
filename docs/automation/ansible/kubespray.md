# Kubespray

To deploy a Kubernetes cluster using Kubespray, follow these structured steps:
### **1. Prepare Infrastructure**
- **Nodes**: Set up at least 3 nodes (1 master, 2 workers) with SSH access. Ensure they meet [Kubernetes system requirements](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#before-you-begin).
- **SSH Configuration**: Use key-based authentication for password-less access.
  ```bash
  ssh-keygen -t rsa -b 4096
  ssh-copy-id user@node-ip
  ```

### **2. Install Dependencies on the Ansible Control Node**
- Install Ansible, Python, Git, and pip.
  ```bash
  sudo apt update && sudo apt install -y ansible git python3-pip
  ```

### **3. Clone Kubespray Repository**
- Clone and checkout the latest stable release (e.g., `v2.24.0`).
  ```bash
  git clone https://github.com/kubernetes-sigs/kubespray.git
  cd kubespray
  git checkout v2.24.0
  ```

### **4. Configure Inventory**
- Copy the sample inventory and update it with your nodes.
  ```bash
  cp -rfp inventory/sample inventory/mycluster
  ```
- Edit `inventory/mycluster/inventory.ini`:
  ```ini
  [all]
  node1 ansible_host=192.168.1.101 ip=192.168.1.101
  node2 ansible_host=192.168.1.102 ip=192.168.1.102
  node3 ansible_host=192.168.1.103 ip=192.168.1.103

  [kube_control_plane]
  node1

  [etcd]
  node1

  [kube_node]
  node2
  node3

  [calico_rr]

  [k8s_cluster:children]
  kube_control_plane
  kube_node
  ```

### **5. Customize Cluster Configuration**
- Modify variables in `inventory/mycluster/group_vars/k8s_cluster/k8s-cluster.yml`:
  ```yaml
  kube_version: v1.28.0
  cluster_name: mycluster.local
  network_plugin: calico
  kube_service_addresses: 10.233.0.0/18
  kube_pods_subnet: 10.233.64.0/18
  ```

### **6. Run the Ansible Playbook**
- Install Python dependencies and execute the playbook.
  ```bash
  sudo pip3 install -r requirements.txt
  ansible-playbook -i inventory/mycluster/inventory.ini --become --user=your_ssh_user cluster.yml
  ```

### **7. Verify Deployment**
- Copy `kubectl` config to your local machine:
  ```bash
  scp your_ssh_user@master-node-ip:~/.kube/config ~/.kube/config
  ```
- Check node status:
  ```bash
  kubectl get nodes
  ```

### **8. Post-Deployment**
- **Networking**: Confirm CNI pods (e.g., Calico) are running:
  ```bash
  kubectl get pods -n kube-system
  ```
- **Deploy a Test App**:
  ```bash
  kubectl create deployment nginx --image=nginx
  kubectl expose deployment nginx --port=80 --type=NodePort
  ```

### **Troubleshooting Tips**
- **Ansible Errors**: Use `-vvv` for verbose output.
- **Node Issues**: Check node logs with `journalctl -u kubelet`.
- **Network Policies**: Ensure firewall rules allow traffic on [required ports](https://kubernetes.io/docs/reference/ports-and-protocols/).

### **Scaling the Cluster**
- Add a new node to `inventory.ini` and run:
  ```bash
  ansible-playbook -i inventory/mycluster/inventory.ini --become --user=your_ssh_user scale.yml
  ```

### **Upgrading Kubernetes**
- Update `kube_version` in `group_vars` and run:
  ```bash
  ansible-playbook -i inventory/mycluster/inventory.ini --become --user=your_ssh_user upgrade-cluster.yml
  ```

### **Key Considerations**
- **High Availability (HA)**: Deploy multiple control-plane nodes and etcd members.
- **Security**: Use Kubespray’s built-in options for TLS, RBAC, and network policies.
- **Backup**: Regularly back up etcd data for disaster recovery.

For detailed options, refer to the [Kubespray Documentation](https://kubespray.io/).
