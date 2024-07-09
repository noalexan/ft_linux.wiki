### What is Cross-Compiling ?

Cross-compiling in the Linux From Scratch (LFS) context involves building the LFS system on a host machine to run on a different target machine. This is particularly useful for creating an LFS system for devices with limited resources, such as embedded systems, by using the more powerful resources of a desktop or server. It ensures the target system can be fully functional and optimized without needing direct development on the less powerful target hardware.  

This build process is based on cross-compilation. Cross-compilation is normally used to build a compiler and its associated toolchain for a machine different from the one that is used for the build. This is not strictly necessary for LFS, since the machine where the new system will run is the same as the one used for the build. But cross-compilation has one great advantage: anything that is cross-compiled cannot depend on the host environment.  

### **Compiling**  
First, take care `$LFS` is still there!  

Then, you can decompress, build, install and cleanup using `cross-toolchain.sh`  

```sh
$LFS/scripts/cross-toolchain.sh
```
