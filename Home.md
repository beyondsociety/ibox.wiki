## **Building Ibox Operating System**

To build Ibox, you will need a Linux environment. This means either a Linux distro, a Virtual Machine running Linux, a Vagrant or Docker host, Windows Subsystem for Linux (WSL) or Cygwin/MinGW on Windows. Setting up a build environment is not needed if you are using a Linux distro or a Virtual Machine runing Linux. 

* To setup a Vagrant Host, see [Setting up Vagrant](https://github.com/beyondsociety/ibox/wiki/Vagrant/)
* To setup a Docker Host, see [Setting up Docker](https://github.com/beyondsociety/ibox/wiki/Docker/)
* To setup Windows Subsystem for Linux **(WSL)**, see [Setting up WSL](https://github.com/beyondsociety/ibox/wiki/Wsl/)
* To Setup Cygwin/MinGW, see [Setting up Cygwin](https://github.com/beyondsociety/ibox/wiki/Cygwin/)

## **Build Instructions**

Ibox is built using the Meson build system, it requires an assembler **(nasm)** and either a gcc cross-compiler or clang/llvm to compile. You will also need a Linux environment to build in and you may have to add permissions to your system to get it to work, on some Linux systems you will have to sudo which is bad. 

- First, you will need to clone the repository with **`git clone`** or download / fork from the repository in the top right corner. This step is unnecessary if you already did this when setting up a build environment. Git clone requires git to be installed if you want to use it.  
- Then, you will need to **`cd`** into the directory where you stored the repository. 
- Before we can build using Meson, we need to make sure the build tools have been created, otherwise the build script will fail. This entails setting up our own cross-compiler and the necessary tools for building Ibox. To build the cross-compiler, we need to **`cd`** into the **tools/scripts** directory and then type **`sh ./cross-compiler.sh`** in the terminal and it will build the cross-compiler. Once it is done building, we need to make sure the tools work and then **cd ..** back to the main directory.
- In the main directory of the terminal, type **`sh ./build.sh`** to run the build script. 

### Update 
The steps above are no longer needed since we have the build script. Instead, just clone the ibox repository and type **`sh ./build.sh`** to run
the build script from the directory. If the script doesn't work, you may first need to type **`chmod u+x build.sh`** and then you should be able to run the script. You will then be provided with a menu like shown below: 

```
Build options for Ibox
-------------------------------------------
1. Run cross-compiler build
2. Run clang build
3. Build toolchain
4. Run iso using Qemu
5. Run iso using Bochs
6. Quit

clear - Clears the screen
```
