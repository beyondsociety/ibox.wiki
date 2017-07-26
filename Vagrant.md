## **How to Set up a Vagrant host**

* In order to use Vagrant, you must first download and install it. You can download it from [https://www.vagrantup.com/downloads.html](https://www.vagrantup.com/downloads.html). Find the version of Vagrant for your Operating System and download it to your system. Install Vagrant where ever you like and then open either a bash terminal or command prompt and type **_vagrant -v_** to see if it is installed correctly. If it works, it should show you the version of Vagrant and options to run it.

* Vagrant boxes require a provider (VM) to run, the easiest to use is Virtualbox but Vagrant supports other providers like Vmware, Parallels, etc. Goto [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads) and download the newest version of Virtualbox for your Operating System. 
* Once downloaded, install Virtualbox where ever you like. Normally if we were creating a normal VM, you would also need to download the VirtualBox Extension Pack but since its required for the Vagrant Virtualbox box, we dont need to download it by itself.

* Once both Vagrant and Virtualbox are installed and working, we need to either clone the ibox-tools repository or download it. 
* Once downloaded, open either a bash terminal on Linux or command prompt on Windows.
* Change directories to ibox-tools/vagrant/
* Type **vagrant up --provision**. This will setup a Ubuntu live image and then build a cross-compiler for Ibox. This will take a few minutes, so now is the time to either get a drink or get up and stretch. 
* Once vagrant is done building the cross-compiler, type **vagrant ssh**. 
* After typing vagrant ssh, this will put you into a Linux environment where we can now build Ibox. 

**See [Building Instructions](https://github.com/beyondsociety/ibox/wiki) on the wiki homepage for further instructions on how to build Ibox.**

## **End Goal**
Eventually will want to setup a Vagrant box that will streamline these instructions and make it easier to build and use a Vagrant box for building Ibox. 

