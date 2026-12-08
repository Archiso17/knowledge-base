# Reset Root Login Password From Console

```bash
#reboot to grub menu and select the kernle that you want to boot in. and then
#press e button to edit the kernel
#put the rd.break at the end of the line linux  #root
rd.break
mount -o remount,rw /sysroot
chroot /sysroot
passwd
touch /.autorelabel
exit
exit
 
```
