## **Building Ibox Operating System**

To Build Ibox, you will need a Linux environment. This means either a Linux distro, a Virtual Machine running Linux, a Vagrant or Docker host, a Windows Subsystem for Linux or Cygwin on Windows. Setting up a build environment is not needed if you are using a Linux distro or a Virtual Machine runing Linux. 

* To setup a Vagrant Host, see [Setting up Vagrant](https://github.com/beyondsociety/ibox/wiki/Vagrant/)
* To setup a Docker Host, see [Setting up Docker](https://github.com/beyondsociety/ibox/wiki/Docker/)
* To setup  Windows Subsystem for Linux, see [Setting up WSL](https://github.com/beyondsociety/ibox/wiki/Wsl/)
* To Setup Cygwin, see [Setting up Cygwin](https://github.com/beyondsociety/ibox/wiki/Cygwin/)

## **Build Instructions**

You need git, make, nasm, clang/llvm or gcc cross-compiler to build Ibox. You may also have to add permissions to your system to get it to work, on some Linux systems you will have to sudo which is bad. 

- First, you need to clone the repository with **git clone** or download / fork from the repository in the top right corner. This step is unnecessary if you already did this when setting up a build environment.
- Then you need to **cd** into the directory where you stored the repository. 
- Before we run **make**, we need to make sure the build tools have been created, otherwise **make** will fail. This entails setting up our own cross-compiler and the necessary tools to build it. This step can be omitted if already done so when setting up a build environment. Otherwise, **cd** into the tools directory and type **sh ./cross-compiler.sh** and it will build. Once done building, make sure the tools work and then **cd ..** back to the main directory.
- In the main directory, type **make** to auto build. 
- Once its done building, type **make bochs** or **make qemu** to run the iso.
- Type **make clean** to clean the build and start over

Ibox is built using **clang** and **LLVM** but also can be built with a **cross-compiled gcc** as well if you want, You just need to edit the rules.mk file and change **CC** from **clang** to **cross-compiled gcc** as well as the **LDFLAGS**. Eventually I want to switch to a build script to detect and auto build based on your installed tools.  
