To get started with the `ft_linux` project, follow these steps:  

### **Clone the Repository**  
```sh
git clone https://github.com/noalexan/ft_linux.git
cd ft_linux
```

### **Create ISO**  
Then the project cloned, you'll need first an iso file to build your LFS in.  
It will fill (and create if not exists) `ft_linux-<your arch>.iso` with `0x00` on `16GiB`:  

```sh
dd if=/dev/zero of=ft_linux-$(uname -m).iso count=16384 bs=1M status=progress
```

### **Create Partitions**  
Now your iso file created you'll need few partitions.  
Here we are going to create a `GUID Partition Table` (`GPT`) with:
* `boot` part with `1G`
* `swap` part with `2G`
* `primary` part with the rest

```sh
fdisk ft_linux-$(uname -m).iso << EOF
o
n
p
1

+1G
n
p
3

+2G
n
p
2


w
EOF
```

### **Mounting**  
Your iso file is ready! Now you have to learn `How to mount ISO file on a linux device?`.  
It is easy as pie, you just need to:  

```sh
sudo losetup --partscan --find --show ft_linux-$(uname -m).iso
```

It will map your iso file into a loop device to interact with.  

now you have to set a filesystem to be able to use your device.  

```sh
sudo mkfs.ext4 /dev/loop0p1
sudo mkfs.ext4 /dev/loop0p2
sudo mkswap    /dev/loop0p3
```

The `/dev/loop0` part is common but may change depending your current setup,  
so if the `losetup` command returns anything else, replace `/dev/loop0` by the result.  

then, use `mount` to mount parts on your system:  

```sh
export LFS=/mnt/lfs
sudo mkdir -pv $LFS
sudo mount /dev/loop0p2 $LFS
sudo mkdir -pv $LFS/boot
sudo mount /dev/loop0p1 $LFS/boot
```

If you want to unbind your iso file:  

```sh
# unmount parts
sudo umount -v /dev/loop0p1
sudo umount -v /dev/loop0p2

# Then, detach your loop device
sudo losetup -d /dev/loop0
```

### **Copy scripts**
You have disk mounted.  
Now, to make the script execution simplier, copy them at the root of your lfs  

```sh
sudo cp -rv scripts $LFS

# Make sure they have execute permission
sudo chmod -v a+x $LFS/scripts/*
```
