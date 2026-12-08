# Linux Labs

```bash
#virutal memory usage
vmstat 1 5
#cpu usage
mpstat 1 5
#process
ps -ef
ps -ef | awk '{print $1}' |sort|uniq -c
#process usage
pidstat 1 5

#io cpu and disk usgage
iostat -xz 1 5

#netowrk usage
sar -n DEV 1 5

#check tcp packets and errors
sar -n TCP,ETCP 1 5

```

```bash
uname -a
#check for old version of linux kernel
ls /boot/vm*
echo 1 > /root/kernel

#check dpkg package
dpkg -l | wc -l

#check the package version using dpkg
dpkg -l | grep -i ssh

```
