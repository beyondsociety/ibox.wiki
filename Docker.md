## **How to setup a Docker Host**

Dockers are containers that consist of virtualized environments that we can use to test and build our operating system on, similar to how virtual machines work. More information on Docker can be found at [Docker Overview](https://docs.docker.com/get-started/overview/).

## **Setting up our Docker Environment**

In order to use docker, we first need to download and install it on our choice of operating system. For Windows and Mac, the easiest way is to use [Docker Desktop](https://docs.docker.com/get-docker/) which sets everything up for us. Docker Desktop is now supported on Linux, so you can download and install it if your preferred distro supports it. If not, you can still install docker from either your bash terminal or distros install manager. 

Once docker is installed, we need to test that it was successfully installed. We can do this by opening a terminal and typing **``$ docker --version``** which if successful will display the current docker version. The next step is to either test the [Docker Installation](https://docs.docker.com/guides/walkthroughs/what-is-a-container/) or just clone the [Ibox repo](https://github.com/beyondsociety/ibox) and run the **``docker.sh``** script from the **``tools/scripts/docker``** directory.