## **How to setup a Docker Host**

Dockers are containers that consist of virtualized environments that we can use to test and build our operating system on, similar to how virtual machines work. More information on Docker can be found at [Docker Concepts](https://docs.docker.com/get-started/#docker-concepts).

**Setting up our Docker Environment**

In order to use docker, we first need to download and install it on our choice of operating system. For Windows and Mac, the easiest way is to use [Docker Desktop](https://docs.docker.com/get-started/#download-and-install-docker-desktop) which sets everything up for us. On Linux, you will need to install docker from either your bash terminal or your distros install manager. 

Once docker is installed, we need to test that it was successfully installed, we can do this by opening a terminal and typing **``$ docker --version``** which if successful will display the current docker version. The next step is to either test the [Docker Installation](https://docs.docker.com/get-started/#test-docker-installation) or just clone the [Ibox repo](https://github.com/beyondsociety/ibox) and run the **``docker.sh``** script from the **``tools/scripts/docker``** directory.