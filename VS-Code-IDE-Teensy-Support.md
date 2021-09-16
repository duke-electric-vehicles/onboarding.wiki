This is a quick tutorial on how to setup your VS Code environment for Teensy development.

## Extensions

The main extension for Teensy development is [PlatformIO](https://platformio.org/). You can install this by just searching for it in the VS Code extensions tab. This provides an environment for compiling and uploading code to a Teensy. Also, make sure you have the standard C/C++ extension installed, since all Teensy code is written in C/C++.

## Example Program

Clone the autonomous-vehicle repo and open up the `platformio_projects/SimplePublisher` in the Platformio IDE. Then, navigate to the `src` folder to view the example publisher code. This code will run on the Teensy and create a ROS publisher. Plug in a Teensy and upload the code with the right pointing arrow in the bottom left.

# Next Step

The next step is to actually run this code and communicate between your host computer and the Teensy. Follow the directions [here](https://github.com/duke-electric-vehicles/autonomous-vehicle#4-the-micro-ros-agent) to get started.