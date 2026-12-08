# Example: Check for leftover services or deployments

(Due to technical issues, the search service is temporarily unavailable.)

To completely remove Envoy Gateway and all associated resources installed via the provided commands, follow these steps:

---

### 1. **Uninstall the Helm Release**
Remove the Envoy Gateway Helm installation:
```bash
helm uninstall eg -n envoy-gateway-system
```

---

### 2. **Delete the Quickstart Resources**
Remove the `quickstart.yaml` resources (Gateway, HTTPRoute, etc.) applied to the `default` namespace:
```bash
kubectl delete -f https://github.com/envoyproxy/gateway/releases/download/latest/quickstart.yaml -n default
```

---

### 3. **Delete the Envoy Gateway Namespace**
Remove the namespace where Envoy Gateway was installed:
```bash
kubectl delete namespace envoy-gateway-system
```

---

### 4. **Delete Custom Resource Definitions (CRDs)**
Envoy Gateway installs CRDs (e.g., `GatewayClass`, `Gateway`, `HTTPRoute`). Delete them explicitly:
```bash
kubectl delete crd \
  gatewayclasses.gateway.networking.k8s.io \
  gateways.gateway.networking.k8s.io \
  httproutes.gateway.networking.k8s.io \
  referencegrants.gateway.networking.k8s.io
```

---

### 5. **Clean Up Lingering Resources**
Check for any remaining resources (e.g., services, secrets) and delete them if needed:
```bash
# Example: Check for leftover services or deployments
kubectl get all -A | grep -i 'envoy'

# Delete specific lingering resources (if found)
kubectl delete service/envoy-gateway -n envoy-gateway-system  # Example
```

---

### 6. **Verify Removal**
Ensure all Envoy-related resources are gone:
```bash
kubectl get pods,svc,ingress -A | grep -i 'envoy'
kubectl get crd | grep -i 'gateway'
```

---

### Summary of Commands
```bash
# Uninstall Helm release
helm uninstall eg -n envoy-gateway-system

# Delete quickstart resources
kubectl delete -f https://github.com/envoyproxy/gateway/releases/download/latest/quickstart.yaml -n default

# Delete namespace
kubectl delete namespace envoy-gateway-system

# Delete CRDs
kubectl delete crd \
  gatewayclasses.gateway.networking.k8s.io \
  gateways.gateway.networking.k8s.io \
  httproutes.gateway.networking.k8s.io \
  referencegrants.gateway.networking.k8s.io
```

This will fully remove Envoy Gateway, its configurations, and all associated Kubernetes resources.

(Due to technical issues, the search service is temporarily unavailable.)

If the `kubectl delete crd` command is stuck in a "pending" state, it typically means there are finalizers blocking the deletion of the Custom Resource Definitions (CRDs). This often happens when there are still resources (e.g., `Gateway`, `HTTPRoute`) referencing these CRDs, or the Envoy Gateway controller is still running and managing them. Here's how to resolve this:

---

### 1. **Delete All Associated Resources First**
Ensure all instances of `Gateway`, `HTTPRoute`, etc., are deleted from **all namespaces**:
```bash
# Delete all Gateways
kubectl delete gateways.gateway.networking.k8s.io --all --all-namespaces

# Delete all HTTPRoutes
kubectl delete httproutes.gateway.networking.k8s.io --all --all-namespaces

# Delete all ReferenceGrants
kubectl delete referencegrants.gateway.networking.k8s.io --all --all-namespaces
```

---

### 2. **Remove Finalizers from CRDs**
Finalizers block deletion until specific cleanup actions occur. If they’re stuck, you can force-remove them:
```bash
# List CRDs and check for finalizers
kubectl get crd <crd-name> -o yaml | grep finalizers -A 1

# Remove finalizers from each CRD
for crd in gatewayclasses.gateway.networking.k8s.io \
            gateways.gateway.networking.k8s.io \
            httproutes.gateway.networking.k8s.io \
            referencegrants.gateway.networking.k8s.io; do
  kubectl patch crd/$crd --type=json \
    -p='[{"op": "remove", "path": "/metadata/finalizers"}]'
done
```

---

### 3. **Force-Delete the CRDs**
If the CRDs are still stuck, force-delete them with:
```bash
kubectl delete crd \
  gatewayclasses.gateway.networking.k8s.io \
  gateways.gateway.networking.k8s.io \
  httproutes.gateway.networking.k8s.io \
  referencegrants.gateway.networking.k8s.io \
  --force --grace-period=0
```

---

### 4. **Verify Envoy Gateway is Fully Uninstalled**
Ensure the Envoy Gateway controller is no longer running:
```bash
kubectl get pods -n envoy-gateway-system  # Should show "No resources found"
kubectl get crd | grep 'gateway.networking.k8s.io'  # Should show no results
```

---

### 5. **If All Else Fails: Delete the Entire Namespace**
If the `envoy-gateway-system` namespace itself is stuck in "Terminating" state:
```bash
# Force-delete the namespace
kubectl delete namespace envoy-gateway-system --force --grace-period=0
```

---

### Why This Happens
- **Finalizers:** CRDs often have finalizers (e.g., `gateway.experimental.envoyproxy.io`) that wait for the controller to clean up resources. If the controller is already uninstalled, these finalizers hang indefinitely.
- **Orphaned Resources:** Existing `Gateway`/`HTTPRoute` objects in your cluster can block CRD deletion.

### Prevention for Future
- Always delete all instances of CRDs (e.g., `Gateway`, `HTTPRoute`) **before** uninstalling the controller.
- Use `helm uninstall` to clean up Helm-managed resources gracefully.

Let me know if you still encounter issues!
