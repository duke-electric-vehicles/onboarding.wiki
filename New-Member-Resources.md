**Interested in:**

Software / ECE? Click [here](#Software-or-ECE)

Mechanical? Click [here](#Mechanical)

## Software or ECE
### Linux Command Line
The Linux Command Line is the foundation for all other software tools we use in DEV. Linux is also widely used throughout Duke CS/ECE courses and in industry.

Here is an online Linux terminal to start practicing some basic commands:

[Online Linux Terminal](https://linuxcontainers.org/lxd/try-it/)

Follow along with this tutorial using the above Linux terminal to learn some basic (but very useful!) commands:

[Linux Command Tutorial](https://ubuntu.com/tutorials/command-line-for-beginners#1-overview) 

### Setting up your own local Linux environment
This step is necessary before continuing on with more advanced tutorials, such as Git or ROS. Follow the tutorial [here](https://github.com/duke-electric-vehicles/onboarding/wiki/Linux-and-Docker-Environment-Setup) to setup your own Linux terminal.

### Git and Github
Our source code is hosted on Github. Github uses a version control software called Git that helps us collaboratively work on software and maintain a changelog. Here is a tutorial on the basics of Git:

[Git Tutorial](https://guides.github.com/activities/hello-world/)

Additionally, we have our own Git tutorial specifically for our workflow:

[DEV Git Workflow](https://github.com/duke-electric-vehicles/onboarding/wiki/DEV-Git-Workflow)

### Python

In DEV, we will mostly be using Python and C/C++ to create our autonomous algorithms. We will use C/C++ for the lower level hardware devices that directly interface with the motors. But, for higher level autonomous algorithms, including trajectory planning and control loops, we will use Python. If you have zero programming experience, look through this introduction to Python [here](https://www.tutorialspoint.com/python/index.htm).

### ***Before continuing, make sure you have fully set up your development environment as indicated [here](https://github.com/duke-electric-vehicles/onboarding/wiki/Linux-and-Docker-Environment-Setup)***

### Robot Operating System (ROS)
ROS is a programming framework that enables communication between multiple computing devices. Look through the conceptual overviews here:

***Important:*** you do not need to install ROS on your own computer. Just read through these resources to get an understanding of the ROS system.
- [ROS Overview](https://docs.ros.org/en/foxy/index.html)
- [ROS Nodes](https://docs.ros.org/en/foxy/Tutorials/Understanding-ROS2-Nodes.html)
- [ROS Topics](https://docs.ros.org/en/foxy/Tutorials/Topics/Understanding-ROS2-Topics.html)
- [Create Workspace](https://docs.ros.org/en/foxy/Tutorials/Workspace/Creating-A-Workspace.html#ros2workspace)
- [Create Package](https://docs.ros.org/en/foxy/Tutorials/Creating-Your-First-ROS2-Package.html#createpkg)

Now, head over to the autonomous-vehicle repo [here](https://github.com/duke-electric-vehicles/autonomous-vehicle) and follow the README document there to get started with our Docker images.

Then, work through creating a publisher and subscriber system. This will involve creating two nodes that communicate with each other over a topic:

[ROS Publisher and Subscriber](https://docs.ros.org/en/foxy/Tutorials/Writing-A-Simple-Py-Publisher-And-Subscriber.html)

## Mechanical

Click [here](https://github.com/duke-electric-vehicles/onboarding/wiki/CAD-Workshop-%231) for the first CAD workshop.