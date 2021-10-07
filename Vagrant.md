## **How to Set up a Vagrant host**

In order to use Vagrant for your virtualized environment, you must first download and install it. You can download it from [Vagrant/Downloads](https://www.vagrantup.com/downloads.html). Find the version of Vagrant for your Operating System and download it to your system. While Vagrant can be installed through your Linux Distro's package manager, the version isn't up to date. Vagrant recommends downloading the newest version from its website, you can install Vagrant wherever you like. 

Once it is downloaded and installed, open either Windows powershell, the Windows command prompt or a bash terminal and type **`vagrant -v`** to see if it is installed correctly. If it works, it should show you the version of Vagrant while **`vagrant -h`** will display the options to run it.

Vagrant boxes require a provider (VM) to run, the easiest to use is VirtualBox but Vagrant supports other providers like VmWare, Parallels, etc. Go to [Virtualbox/Downloads](https://www.virtualbox.org/wiki/Downloads) and download the newest version of VirtualBox for your Operating System. Once downloaded, install VirtualBox wherever you like. Normally if we were creating a normal VM, you would also need to download the **VirtualBox Extension Pack** but since its required to build the Vagrant box, we don't need to download it.  

### **Using Hyper-v instead of VirtualBox for the provider** 

### **Running Vagrant on WSL**

While Vagrant will run on Windows Subsystem for Linux (WSL), its not worth the effort in my opinion as it takes a lot of work to get it to run. Also, trying to run a virtual Linux environment inside another virtual like Linux environment seems counter-intuitive. The whole purpose of Windows Subsystem for Linux (WSL) on Windows is to eliminate other tools like Vagrant and Docker. If you need access to other Linux distros in Windows, WSL has other flavors to choose from while runing Mac can be done from a native build of Vagrant through the command prompt, Windows powershell or git on bash.  

If you want to try and run vagrant in WSL, there are a number of things that you must be aware of in order to get it to work. Vagrant has documentation to help with this, you can find it at [Vagrant/WSL](https://www.vagrantup.com/docs/other/wsl). Version 2.2.10 has a socket issue with the port forwarding of the VM and so you must use version 2.2.9 for Vagrant to work in WSL. Vagrant will run just fine in WSL without installing Vagrant in Windows but you won't have access to Vagrant outside of WSL which means it won't work in Windows powershell, the command prompt, or git on bash. If you want access to Vagrant outside of WSL, you must install the same version as in WSL or it will error out. 

## **Setting up the build environment**

Once both Vagrant and VirtualBox are installed and working, we need to either **`git clone`** the ibox repository or fork / download it from the top right hand corner of the repository. Once downloaded, open either a bash terminal on Linux, a command prompt or powershell on Windows. Change directories to **`ibox/tools/vagrant/`** and type **`sh ./setup.sh`**. This will setup a Ubuntu live image and then build a cross-compiler for Ibox. This will take a few minutes, so now is the time to either get a drink or get up and stretch. Once vagrant is done building, you will be put into a Linux environment where we can now build Ibox. 

The last thing we need to do is to see if our cross-compiler works. In order to do this, we just need to type **`i686-elf-gcc -v`** and **`i686-elf-ld -v`** in a bash terminal. At first you will probably get an error about not finding the compiler and linker. All you have to do is type **`export PATH="$PREFIX/bin:$PATH"`** in the terminal. If you want to make it permanent, just add this to your **`.profile`** and your good to go. **PREFIX** is where we installed the cross-compiler to, in other words **/usr/local/cross**.

**See [Building Instructions](https://github.com/beyondsociety/ibox/wiki) on the wiki homepage for further instructions on how to build Ibox.**

### **End Goal**
Eventually I want to setup a Vagrant box that will streamline these instructions and make it easier to build and use a Vagrant box for building Ibox. 

