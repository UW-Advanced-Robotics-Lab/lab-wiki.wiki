# Ubuntu Setup
## General Linux Ubuntu Setup 
> ⚠️ Noetic works, melodic works, up to you.
1. install ROS noetic: http://wiki.ros.org/noetic/Installation/Ubuntu
     a. In case this method does not work for Noetic, use https://varhowto.com/install-ros-noetic-ubuntu-20-04/
2. create a catkin work space: http://wiki.ros.org/catkin/Tutorials/create_a_workspace

## ROS Kinetic Setup (for Ubuntu 16.04)
1. Follow steps in: https://copyfuture.com/blogs-details/202201090138336289
2. In case the repo for Kinetic is still online, refer to https://blog.csdn.net/HelloJinYe/article/details/109104249. Install the 'desktop-full' version, if possible. Else, you can stay with just the 'desktop' version.

### Barrett WAM Arm (ArUco Demo)
1. clone WAM arm scripts: https://github.com/UW-Advanced-Robotics-Lab/barrett-wam-arm
2. install gripper controllers and missing packages needed:
```
$ sudo apt-get install ros-noetic-gripper-action-controller

$ sudo apt-get install ros-noetic-joint-trajectory-controller

$ sudo apt install protobuf-c-compiler 

```

# WAM PC Setup:

## Install Libbarrett hardware (external PC) direct support through PEAK USB CAN
- install ros pkg barrett from manufacture: https://support.barrett.com/wiki/WAM/InstallBarrettRosPkg
	- install under catkin_ws/src
- install libbarrett : https://support.barrett.com/wiki/Libbarrett/Installation
	- clone `git clone https://git.barrett.com/software/libbarrett` into `src`
	- `cd ~/libbarrett/scripts` and install `sh ./install_dependencies.sh`

## CF WAM Internal PC Setup:
### Re-Install CF:
- Clear CF card and delete all occupied spaces
- install on a Ubuntu PC by running scripts in https://support.barrett.com/wiki/WAM/CreateCF
	- Download the install bash script, and modify the grep such that it installed at the disk you specified under /dev/sd##
### Install End-of-service ROS:
- http://wiki.ros.org/SnapshotRepository

- build a custom local rosdep: https://chowdera.com/2022/01/202201171917303691.html

- install hydro dependencies
```
sudo apt-get install ros-hydro-sensor-msgs
sudo apt-get install ros-hydro-sensor-msgs


----
rosdep install --from-paths src/ --ignore-src --rosdistro hydro
```