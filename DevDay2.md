# Dev Day 2

Next, I will setup the development environment. All code is developed in Java using Eclipse as IDE. 

## Environment
My host system is a Windows 10 box. My development environment should be isolated from the rest of my system. I also want to reproduce and share the environment. So, virtualization is the way to go. The options are
* System virtualization using [Vagrant](https://www.vagrantup.com/) to automate the process
* Application virtualization using [Docker](https://www.docker.com/)

I decided to go for Docker due to my interest in this technology. For running Docker on Windows [VirtualBox](https://www.virtualbox.org/) is required. In the case, it does not work out, it is easy to switch to a full system virtualization.

### Docker
Under Windows Docker can be easily setup using [docker machine](https://docs.docker.com/machine/). I downloaded VirtualBox and the Docker Toolbox and followed the instructions. Please note to check whether the virtualization capability of your system is enabled.

