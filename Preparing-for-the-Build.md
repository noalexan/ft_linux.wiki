For this step you need to switch user to `root` by using:  
```sh
sudo su -
```

And, a very important point, you have to keep the `$LFS` var set.  
**If you make a mistake while installing a packet, you can make your Operating System unusable!**  
Remind to check if `$LFS` is still set  
```sh
export LFS=/mnt/lfs
```

### • **Download all needed packages**  
There is a list who contains all download links.  
Just get it by using:  

```sh
wget https://www.linuxfromscratch.org/lfs/view/stable/wget-list-sysv
```

Then, you have to list, now download time!  

```sh
# Prepare the destination dir
mkdir -v $LFS/sources
chmod -v a+wt $LFS/sources

# And...
wget --input-file=wget-list-sysv --continue --directory-prefix=$LFS/sources
```

When you finished to download all tarball and some patches you can check the integrity of each ones

```sh
wget https://www.linuxfromscratch.org/lfs/view/stable/md5sums --directory-prefix=$LFS/sources

pushd $LFS/sources
  md5sum -c md5sums
popd
```

If you made the mistake of "Downloading without be root" you can change owner but take care, you are not supposed to be a standard user right now...

```sh
chown root:root $LFS/sources/*
```

### • **Creating of minimal directory layout**  
Now, you are going to create your first "real" directories for your filesystem.  

```sh
mkdir -pv $LFS/{etc,var} $LFS/usr/{bin,lib,sbin}

for i in bin lib sbin; do
  ln -sv usr/$i $LFS/$i
done

case $(uname -m) in
  x86_64)
    mkdir -pv $LFS/usr/lib64
    ln -sv usr/lib64 $LFS/lib64
  ;;
esac

# This is a temporary directory who will contains cross-compiling tools
mkdir -pv $LFS/tools
```

This directories will contains all configurations, libs, tools, etc. for all programs that you decided to install  

### • **Creating `lfs` user**  
The `lfs` will be used to setup your LFS until you are able to `chroot` inside as `root`  

```sh
groupadd lfs
useradd -s /bin/bash -g lfs -m -k /dev/null lfs

# Set a password for your new user
passwd lfs

# Give him access to all your LFS to install tools as you want
chown -v lfs $LFS/{usr{,/*},lib,var,etc,bin,sbin,tools}
case $(uname -m) in
  x86_64) chown -v lfs $LFS/lib64 ;;
esac
```

Then, take place in his body...  

```sh
su - lfs
```

### • **Set the `lfs` user environment**  
Generate your config with this commands.  
It will set your needed variable on each login.  

```sh
cat > ~/.bash_profile << "EOF"
exec env -i HOME=$HOME TERM=$TERM PS1='\u:\w\$ ' /bin/bash
EOF
```

```sh
cat > ~/.bashrc << "EOF"
set +h
umask 022
LFS=$LFS
LC_ALL=POSIX
LFS_TGT=$(uname -m)-lfs-linux-gnu
PATH=/usr/bin
if [ ! -L /bin ]; then PATH=/bin:$PATH; fi
PATH=$LFS/tools/bin:$PATH
CONFIG_SITE=$LFS/usr/share/config.site
export LFS LC_ALL LFS_TGT PATH CONFIG_SITE
EOF

# Optional, it make the `make` command able to spawn $(nproc) threads.
# It can decrease your build time but also generate error on package who
# does not support the `-j` argument
cat >> ~/.bashrc << "EOF"
export MAKEFLAGS=-j$(nproc)
EOF
```

All done! There is nothing left to enable this config  

```sh
source ~/.bash_profile
```
