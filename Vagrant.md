## **How to Set up a Vagrant host**

* In order to use Vagrant, you must first download and install it. You can download it from [Vagrant/Downloads](https://www.vagrantup.com/downloads.html). Find the version of Vagrant for your Operating System and download it to your system. Install Vagrant wherever you like and then open either a bash terminal or command prompt and type `vagrant -v` to see if it is installed correctly. If it works, it should show you the version of Vagrant and options to run it.

* Vagrant boxes require a provider (VM) to run, the easiest to use is Virtualbox but Vagrant supports other providers like Vmware, Parallels, etc. Go to [Virtualbox/Downloads](https://www.virtualbox.org/wiki/Downloads) and download the newest version of Virtualbox for your Operating System. Once downloaded, install Virtualbox wherever you like. Normally if we were creating a normal VM, you would also need to download the **VirtualBox Extension Pack** but since its required to build the Vagrant box, we don't need to download it. 
* Once both Vagrant and Virtualbox are installed and working, we need to either clone the ibox-tools repository or download it. Once downloaded, open either a bash terminal on Linux or command prompt on Windows.
* Change directories to `ibox-tools/vagrant/` and type `vagrant up --provision`. This will setup a Ubuntu live image and then build a cross-compiler for Ibox. This will take a few minutes, so now is the time to either get a drink or get up and stretch. 
* Once vagrant is done building the cross-compiler, type `vagrant ssh`. After typing vagrant ssh, this will put you into a Linux environment where we can now build Ibox. 
* The last thing we need to do is to see if our cross-compiler works. In order to do this, we just need to type `i686-elf-gcc -v` and `i686-elf-ld -v`in a bash terminal. At first you will probably get an error about not finding the compiler and linker. All you have to do is type `export PATH="$PREFIX/bin:$PATH"`in the terminal. If you want to make it permanent, just add this to your ~./bash_profile and your good to go. **PREFIX** is where we installed the cross-compiler to, in other words **/usr/local/cross**.

**See [Building Instructions](https://github.com/beyondsociety/ibox/wiki) on the wiki homepage for further instructions on how to build Ibox.**

## **End Goal**
Eventually will want to setup a Vagrant box that will streamline these instructions and make it easier to build and use a Vagrant box for building Ibox. 

