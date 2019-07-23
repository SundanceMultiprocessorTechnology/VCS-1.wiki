# Installing ROS on the VCS-1
This tutorial will guide users to install [ROS Lunar](http://wiki.ros.org/lunar/Installation/Ubuntu) on the EMC2-Zxxxx.

## Prerequisites
* PC running Ubuntu 18.04 [i386,x86_64] LTS (or later).
* Sundance's EMC2 populated with a Zynq 7 Series or Zynq UltraScale+ Series.
* Ubuntu 18.04 [Arm32,Arm64] running on the EMC2-Zxxxx (instructions available)

## Installation

### Configure your Ubuntu repositories

Setup the EMC2-Zxxxx to accept software from packages.ros.org.

```
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

sudo apt-key adv --keyserver hkp://ha.pool.sks-keyservers.net:80 --recv-key 421C365BD9FF1F717815A3895523BAEEB01FA116
```
If you experience issues connecting to the keyserver, you can try substituting hkp://pgp.mit.edu:80 or hkp://keyserver.ubuntu.com:80 in the previous command.

Installation

First, make sure your Ubutntu package index is up-to-date:
```
sudo apt update
```
Desktop-Full Install: (Recommended) : ROS, rqt, rviz, robot-generic libraries, 2D/3D simulators, navigation and 2D/3D perception
```
sudo apt-get install ros-lunar-desktop-full
```
### Initialize rosdep

Before you can use ROS, you will need to initialize rosdep. rosdep enables you to easily install system dependencies for source you want to compile and is required to run some core components in ROS.
```
sudo rosdep init
rosdep update
```
### Environment setup

It's convenient if the ROS environment variables are automatically added to your bash session every time a new shell is launched:
```
echo "source /opt/ros/lunar/setup.bash" >> ~/.bashrc
source ~/.bashrc
```

### Dependencies for building packages

Up to now you have installed what you need to run the core ROS packages. To create and manage your own ROS workspaces, there are various tools and requirements that are distributed separately. For example, rosinstall is a frequently used command-line tool that enables you to easily download many source trees for ROS packages with one command.

To install this tool and other dependencies for building ROS packages, run:
```
sudo apt install python-rosinstall python-rosinstall-generator python-wstool build-essential
```
### Create a ROS Workspace

Create and build a catkin workspace:
```
mkdir -p ~/catkin_ws/src
cd ~/catkin_ws/
catkin_make
```

The catkin_make command is a convenience tool for working with catkin workspaces. Running it the first time in your workspace, it will create a CMakeLists.txt link in your 'src' folder. Additionally, if you look in your current directory you should now have a 'build' and 'devel' folder. Inside the 'devel' folder you can see that there are now several setup.*sh files. Sourcing any of these files will overlay this workspace on top of your environment. To understand more about this see the general catkin documentation: catkin. Before continuing source your new setup.*sh file:
```
source devel/setup.bash
```
To make sure your workspace is properly overlayed by the setup script, make sure ROS_PACKAGE_PATH environment variable includes the directory you're in.
```
echo "export PATH='$PATH:$HOME/catkin_ws/src'" >> ~/.bashrc
source ~/.bashrc
```
If everything went well the User should be able to start ROS by running the following command
```
roscore
```
For the next steps, Sundance encourage Users to follow the ROS tutorials that can be found in [ROS website](http://wiki.ros.org/ROS/Tutorials).

[Return home](https://github.com/SundanceMultiprocessorTechnology/VCS-1/wiki/Home)