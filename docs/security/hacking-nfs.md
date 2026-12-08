# Hacking NFS

## what is NFS?
A files sharing Protocol 

## NFS Versions
NFS v2 
NFS v3
NFS v4

## NFS v3 Architecture

NFSv3 is based on RPC  which is inherently insecure 

## NFS v4 
- In NFSv4 , there is no more rpcbind and portmapper.
    
- In NFSv3 there is a nfslock service which that starts the appropriate RPC processes to allow NFS clients to lock files on the server but NFSv4 has native file locking mechanisem.
- In NFSv3 rpc.mountd service is responsible for mounting and unmounting of file systems, In NFSv4 there no rpc.mound.
- While NFSv3 Works with TCP/UDP ports, NFSv4 just works with TCP

## Setup NFS

![Pasted image 20250630141419](../assets/pasted-image-20250630141419.png)

![Pasted image 20250630141445](../assets/pasted-image-20250630141445.png)

![Pasted image 20250630141534](../assets/pasted-image-20250630141534.png) 

![Pasted image 20250630141554](../assets/pasted-image-20250630141554.png)

![Pasted image 20250630141904](../assets/pasted-image-20250630141904.png)

![Pasted image 20250630142039](../assets/pasted-image-20250630142039.png)

![Pasted image 20250630142144](../assets/pasted-image-20250630142144.png)

NFS server IP : 
192.168.17.20 - can be change depends on your req.

NFS is a RPC bases service that relies on port 111 to locate other NFS services like mountd
Information Gathering:

Scanning NFS share on 192.168.17.20
```bash
rpcinfo -p 192.168.17.20
```

o/p:
![Pasted image 20250630142907](../assets/pasted-image-20250630142907.png)

port 111 and 2049
service name: portmapper, nfs, mountd, nlockmgr and status

----------

## mount a nfs share
```bash
mkdir /mnt/nfs
mount -t nfs 192.168.17.20:/nfsshare /mnt/nfs 
```

Scanning Using Nmap
nmap -v -sS -A -T4 192.168.17.20

![Pasted image 20250701125937](../assets/pasted-image-20250701125937.png)
![Pasted image 20250701130013](../assets/pasted-image-20250701130013.png)

![Pasted image 20250701130055](../assets/pasted-image-20250701130055.png)

## arp spoof
```bash
arpspoof -i eth0 -t 1.1.1.1 2.2.2.2

arpspoof -i eth0 -t 2.2.2.2 1.1.1.1
```
