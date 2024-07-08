Ok, it's cooler now  

### **What is `chroot` ?**  
Chroot, short for "change root," is a process used in Linux From Scratch (LFS) to create a separate, isolated environment within your existing operating system. This environment acts as the root directory for the LFS build, ensuring that the compilation and configuration of the new LFS system do not interfere with the host system. This isolation is crucial for building a clean and independent Linux system from scratch.  

### **Changing Ownership**  
Now, we've finished with `lfs`, become `root` and run:  

```sh
chown -R root:root $LFS/{usr,lib,var,etc,bin,sbin,tools}
case $(uname -m) in
  x86_64) chown -R root:root $LFS/lib64 ;;
esac
```

We won't reuse `lfs` user do what you want with him...  
So, all directories/files are now owned by `root`  

### **Preparing Virtual Kernel File Systems**  
We will create all directories needed by a system to interact with hardware and programs...  

```sh
mkdir -pv $LFS/{dev,proc,sys,run}
```

And bind them on their equivalent on your computer.  

```sh
mount -v --bind /dev $LFS/dev
mount -vt devpts devpts -o gid=5,mode=0620 $LFS/dev/pts
mount -vt proc proc $LFS/proc
mount -vt sysfs sysfs $LFS/sys
mount -vt tmpfs tmpfs $LFS/run

if [ -h $LFS/dev/shm ]; then
  install -v -d -m 1777 $LFS$(realpath /dev/shm)
else
  mount -vt tmpfs -o nosuid,nodev tmpfs $LFS/dev/shm
fi
```

Each times you want to `chroot` in `$LFS`, you should bind directories like this and then run:  

```sh
chroot "$LFS" /usr/bin/env -i   \
    HOME=/root                  \
    TERM="$TERM"                \
    PS1='(lfs chroot) \u:\w\$ ' \
    PATH=/usr/bin:/usr/sbin     \
    MAKEFLAGS="-j$(nproc)"      \
    TESTSUITEFLAGS="-j$(nproc)" \
    /bin/bash --login
```

And when you want to exit, first exit your `chroot` and just run:  

```sh
mountpoint -q $LFS/dev/shm && umount $LFS/dev/shm
umount $LFS/dev/pts
umount $LFS/{sys,proc,run,dev}
```
