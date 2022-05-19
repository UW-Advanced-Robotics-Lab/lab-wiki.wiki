# Ubuntu Setup
## General Linux Ubuntu Setup 
> ⚠️ Noetic works, melodic works, up to you.
1. install ROS noetic: http://wiki.ros.org/noetic/Installation/Ubuntu
> a. In case this method does not work for Noetic, use https://varhowto.com/install-ros-noetic-ubuntu-20-04/
2. create a catkin work space: http://wiki.ros.org/catkin/Tutorials/create_a_workspace

## ROS Kinetic Setup (for Ubuntu 16.04)
1. Follow the steps listed in https://varhowto.com/install-ros-noetic-ubuntu-20-04/ and replace 'noetic' with 'kinetic'. Afterwards, you can stick to the setup mentioned at ullet 1.5 and below (http://wiki.ros.org/kinetic/Installation/Ubuntu)
a. When you are updating 'rosdep update', since you are installing an EOL version, remember to append the command '--include-eol-distros'; that way, you will have access to the EOL distro of 'Kinetic'
2. In case the above method does not work, follow steps in: https://copyfuture.com/blogs-details/202201090138336289
3. There may be instances where not all the packages necessary have been installed. In that case, install them individually 'sudo apt install ros-kinetic-<name of package>' (source: https://answers.ros.org/question/281917/cannot-launch-node-of-type/)
3. A good source to know why somethings you are doing in the installation process (in case you're new to Linux) (https://www.youtube.com/watch?v=FUy_mu5Fa8A)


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