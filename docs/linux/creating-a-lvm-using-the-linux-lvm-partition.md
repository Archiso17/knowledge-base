# Creating A LVM Using The Linux LVM Partition

1. list the physical partition 
```bash
 lsblk
```
		 
![Pasted image 20250109222919](../assets/pasted-image-20250109222919.png)

2. create the physical volume
```bash
pvcreate /dev/nvme0n1p1
```
![Pasted image 20250109223210](../assets/pasted-image-20250109223210.png)

3. extend the existing volume group
Before
![Pasted image 20250109223503](../assets/pasted-image-20250109223503.png)
After extending
```bash
vgextend ubuntu-vg /dev/nvme0n1p1
```
![Pasted image 20250109223552](../assets/pasted-image-20250109223552.png)
*Note: 25gb has been added to vg*

4. create lvm using the free VG
![Pasted image 20250109223728](../assets/pasted-image-20250109223728.png)
*note: existing lvm partition*
5. extend the lvm
```bash
	lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```
![Pasted image 20250109224747](../assets/pasted-image-20250109224747.png)
5. grow the xfs filesystem for the ubuntu-lv 
	```bash
	xfs_grow /
```

6. growing the ext4 filesystem
	```
	resize2fs /dev/mapper/vgname-root
	```
