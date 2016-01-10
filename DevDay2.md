# Dev Day 2

Next, I will setup the development environment. All code is developed in Java using Eclipse as IDE. Downloading and installing the stuff takes longer than expected. 

## Environment Choices
My host system is a Windows 10 box. My development environment should be isolated from the rest of my system. I also want to reproduce and share the environment. So, virtualization is the way to go. The options are
* System virtualization using [Vagrant](https://www.vagrantup.com/) to automate the process
* Application virtualization using [Docker](https://www.docker.com/)

I decided to go for Docker due to my interest in this technology. For running Docker on Windows [VirtualBox](https://www.virtualbox.org/) is required. In the case, it does not work out, it is easy to switch to a full system virtualization.

## Docker
Under Windows Docker can be easily setup using [docker machine](https://docs.docker.com/machine/). Please note to check whether the virtualization capability of your system is enabled. Best is to download the Docker Client including Virtualbox, Docker Machine, Kitematic etc. I followed the [instructions for Windows](https://docs.docker.com/engine/installation/windows/). Basically, everything runs automatically.

After the installation I started Kitematic. It starts the Boot2Docker VM and afterwards an image can be downloaded.
I started to download an image with Eclipse installed. The download took very long and meanwhile I found [some articles](https://hub.docker.com/r/joemat/docker-eclipse-for-rcp/) about running GUI apps in Docker using X11 sockets. Since I use Windows I wonder whether using Remote Desktop could be used instead of X11 sockets. [Virtualbox provides a RDP Server](https://www.virtualbox.org/manual/ch07.html) for each VM. I haven't tested it yet.

My dev environment will need more than a single application. Docker will probably require me to iterate through writing and testing Dockerfiles. Furthermore, files need to be shared between the apps. I realized that Docker may take me too long to setup everything. At this point I stopped using Docker. 

## Virtual Machine
The Docker Client installation provided a Virtualbox installation. I have previously virtualized my old Win7 laptop and simply use that image to continue. Regarding Vagrant, I used Vagrant under Linux beforehand, but haven't tried it under Windows yet. My image booted up and I could continue with the setup.

## Dev Environment Configuration
The development setup steps for the VM environment:
* start Oracle Virtualbox, startup the Win7 image
* download and install a recent [JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* download install [Eclipse Mars with modelling tools](http://www.eclipse.org/downloads/packages/eclipse-modeling-tools/mars1), latter is important for UMPLE
* download install [Desktop GitHub](https://desktop.github.com/): since it requires a .NET 4.5 framework the installation took really long
* install UMPLE Eclipse plugin, [instruction](https://github.com/umple/umple/wiki/InstallEclipsePlugin): this is just copy and paste into Eclipse's plugin dir
* download and install [StarUML2](http://staruml.io/)
* download and install the [Markdown editor](https://marketplace.eclipse.org/content/markdown-text-editor) and the [GFM viewer](https://marketplace.eclipse.org/content/github-flavored-markdown-viewer-plugin-eclipse) for editing GitHub markdown and wiki pages
* download and install the [Buildship gradle pluging](http://projects.eclipse.org/projects/tools.buildship)
* install of tools for automatic unit test generation is still pending

## Gradle Build System

The Eclipse environment includes the [gradle plugin from Buildship](http://projects.eclipse.org/projects/tools.buildship). Gradle is used to build the project and to generate further UMPLE output, e.g. UML and statechart diagrams from UMPLE files.

If you have already a project, which does not use gradle, then add a ``build.gradle`` file in the project root and import the existing _open_ project as the _same_ gradle project in Eclipse. The project will get a gradle decoration when successful.

[[img/gradle_decoration.png]] 

**Important**
> Before starting to use gradle make sure you have created an appropriate `.gitignore` file and place it into the project's root dir. You may generate one using https://www.gitignore.io/.

See the project's configuration for the `.gitignore` file below.
[[img/gitignore.png]]

This is the file generated for the Battleship project.

[[https://raw.githubusercontent.com/cdeck3r/BattleShip/umpletest/.gitignore]]
