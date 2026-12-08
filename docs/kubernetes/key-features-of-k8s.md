# Key Features Of K8s

**Service discovery and load balancing**
	1. services are dynamically created
	2. Pod has its own dynamic IP
	3. what if pod goes down? the ip will be change
	4. there need  another way to discover the pod 
		1.coredns
		2.service 
Automatic rollout and rollback
	1. rollout - update the current application to new release without or minimal downtime in k8s environment.
	2. by creating antoher replica through replicaset to created new deployment for new changes of the application and then gradually removing the old replica.
	3. rollback - reverting the current depolyment to previous stable release/version 
	4. usefull if the pods doesnot pass the health check or any issues found on the current application

Automatic bin packing
	1.  automatic bin packing refers how k8s assign pods onto the node in a cluster automatically internally.
	2.  how it does,filter, scoring and placement
	3. how we can do ourselves: node affinity, anti-affinity,taints and tolerations.

**Self-healing**
	1. auto heal/create new pod if desired pod are not running by defining in objects like deployment ,replicasets and statefulsets

**Secret and configuration management**
	1. main aim is to decouple configuration data from the application code
	2. by defining in the kind for Secret and ConfigMap in yaml file
