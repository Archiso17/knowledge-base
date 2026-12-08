# CNI In K8s

**pod to pod network** 
- done through cni plugins
1. allocate an ip address (by calling an IPAM plugin)
2. add a network interface into the pods network namespace
3. configure the interface and routes
