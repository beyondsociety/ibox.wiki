## **How to Set up a Vagrant host**

* Download Vagrant and Virtualbox. 
* Clone or download the Ibox repository. 
* Open either a bash terminal on Linux or command prompt on Windows.
* Cd to ibox/vagrant/
* Type **vagrant up --provision**. This will setup a Ubuntu live image and then build a cross-compiler for Ibox. This will take a few minutes, so now is the time to either get a drink or get up and stretch. 
* Once vagrant is done building the cross-compiler, type **vagrant ssh**. 

After typing vagrant ssh, this will put you into a Linux environment where we can now build Ibox. Type **cd ..** to go back to the previous folder. Type **make** to build Ibox and once its done, type **make qemu** or **make bochs** to test the image.


