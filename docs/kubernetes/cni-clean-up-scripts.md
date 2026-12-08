1. kubectl delete installation default
2. kubectl delete -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.2/manifests/tigera-operator.yaml
3. kubectl delete namespace calico-system
# CNI Clean Up Scripts

1. curl https://raw.githubusercontent.com/projectcalico/calico/v3.27.2/manifests/calico.yaml -o calico.yaml
2. grep -n -B 1 -A 3 "CALICO_IPV4POOL_CIDR" calico.yaml
3. awk 'NR==4939 {$0="              value: \"**********/16\""} {print}' calico.yaml > calico_modified.yaml && \
mv calico_modified.yaml calico.yaml && \
grep -A 2 "CALICO_IPV4POOL_CIDR" calico.yaml
4. kubectl apply -f calico.yaml
5. sleep 30 && kubectl get pods -A

# Reset the Clusters
1. kubeadm reset -f
2. rm -rf /etc/cni/net.d
3. iptables -F && iptables -t nat -F && iptables -t mangle -F && iptables -X
4. rm -rf $HOME/.kube
