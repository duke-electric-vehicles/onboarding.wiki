Before you can start contributing to our code repositories, you will need to setup a development environment. This will involve two initial steps: creating a Linux environment, and installing Docker. 

### 1. Creating a Linux Environment

Linux is an operating system, just like macOS or Windows, which is widely favored by programmers due to its flexibility, compatibility, and powerful command line tools. Almost all of our development will occur through a Linux based environment.

#### Mac

Since the macOS is based of Unix (predecessor to Linux), most of the important Linux command line tools we will be using are already natively installed. Later on, you may want to partition your hardrive to run a complete version of Linux, but for now, you can skip directly to the next step.

#### Windows

Unlike macOS, Windows does not support Linux natively. However, Microsoft does provide the Windows Subsystem for Linux (WSL). WSL is essentially a command line only virtual machine the runs a full instance of Ubuntu, a common Linux distribution. Follow the instructions [here](https://docs.microsoft.com/en-us/windows/wsl/install-win10) to install WSL. You will be following the manual installation instructions, and choose to install WSL 2 when prompted. In step 6, make sure to install **Ubuntu 20.04 LTS** from the Microsoft Store.

### 2. Install Docker

Docker is virtualization software that allows us to create consistent runtime environments through the use of containers. You can think of a container as a virtual machine with only a command line interface. Containers are created through the use of Dockerfiles, which specify exactly what software dependencies, libraries, and configuration files are needed. This allows us to easily create reliable and consistent environments that are seperated from your own computer. If something bad happens in a container, you can always just delete the container and start with a fresh one. The same cannot be said for your host computer.

#### Mac

Installation instructions for Docker Desktop for Mac are [here](https://docs.docker.com/docker-for-mac/install/).

#### Windows

For the Windows installation, we need to make sure that Docker is integrated with the WSL environment. Follow the instructions [here](https://docs.docker.com/docker-for-windows/wsl/) to install Docker Desktop and setup the integration with WSL.

---

### **You have now finished setting up your Linux development environment with Docker! All future tutorials will assume you are working in this environment. For macOS users, that will be your default Terminal, and for Windows, it's your WSL environment.**