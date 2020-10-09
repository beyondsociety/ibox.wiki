## **How to Set up a Vagrant host**

><u>**Disclaimer:**</u> This guide is for setting up a Linux environment for ibox on Windows 10. While Vagrant supply's downloads for Linux and Mac, there is no reason to use Vagrant on those Operating Systems unless you want to test out other distros or have a need to run a customized environment on Linux or Mac.

In order to use Vagrant on Windows, you must first download and install it. You can download it from [Vagrant/Downloads](https://www.vagrantup.com/downloads.html). Find the version of Vagrant for your Operating System and download it to your system. Install Vagrant wherever you like and then open either a bash terminal or command prompt and type **`vagrant -v`** to see if it is installed correctly. If it works, it should show you the version of Vagrant and options to run it.

Vagrant boxes require a provider (VM) to run, the easiest to use is VirtualBox but Vagrant supports other providers like VmWare, Parallels, etc. Go to [Virtualbox/Downloads](https://www.virtualbox.org/wiki/Downloads) and download the newest version of VirtualBox for your Operating System. Once downloaded, install VirtualBox wherever you like. Normally if we were creating a normal VM, you would also need to download the **VirtualBox Extension Pack** but since its required to build the Vagrant box, we don't need to download it. 

### **Running Vagrant on WSL**
You should be able to run Vagrant on Windows Subsystem for Linux as there is documentation for it, but not sure how well it is supported. I tried to get Vagrant to run on WSL/WSL2 but ran into issues and not sure if it is a compatibility issue between Vagrant and VirtualBox, an issue with hyper-virtualization that I was testing on Win 10, or how WSL/WSL2 works internally. 

Trying to run a virtual Linux environment inside another virtual like Linux environment seems counter-intuitive and isn't worth the effort in my opinion to make it work. The whole purpose of Windows Subsystem for Linux on Windows is to eliminate other tools like Vagrant and Docker. If you need access to other Linux distros in Windows, WSL has other flavors to choose from while runing Mac can be done from a native build of Vagrant through the command prompt, powershell or git on bash.

## **Setting up the build environment**

Once both Vagrant and VirtualBox are installed and working, we need to either **`git clone`** the ibox repository or fork / download it from the top right hand corner of the repository. Once downloaded, open either a bash terminal on Linux or command prompt on Windows.

Change directories to **`ibox/tools/vagrant/`** and type **`sh ./setup.sh`**. This will setup a Ubuntu live image and then build a cross-compiler for Ibox. This will take a few minutes, so now is the time to either get a drink or get up and stretch. Once vagrant is done building, you will be put into a Linux environment where we can now build Ibox. 

The last thing we need to do is to see if our cross-compiler works. In order to do this, we just need to type **`i686-elf-gcc -v`** and **`i686-elf-ld -v`** in a bash terminal. At first you will probably get an error about not finding the compiler and linker. All you have to do is type **`export PATH="$PREFIX/bin:$PATH"`** in the terminal. If you want to make it permanent, just add this to your **`.profile`** and your good to go. **PREFIX** is where we installed the cross-compiler to, in other words **/usr/local/cross**.

**See [Building Instructions](https://github.com/beyondsociety/ibox/wiki) on the wiki homepage for further instructions on how to build Ibox.**

### **End Goal**
Eventually will want to setup a Vagrant box that will streamline these instructions and make it easier to build and use a Vagrant box for building Ibox. 

