> ⚠️ Last updated: Jan 20, 2022

# Recommended Tool-sets:
## oh-my-zsh
- install zsh first `sudo apt install zsh`
- https://github.com/ohmyzsh/ohmyzsh

## tmux
- https://linuxize.com/post/getting-started-with-tmux/
- Pretty/Easy-to-use Custom Mod: https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/ (except ctrl-b mod)

## Fan-Control
- https://github.com/yqlbu/fan-control

----
# JETSON - VISION - ARUCO:
## Ubuntu 18.04
- To install Jetson Ubuntu, we need to use *SDK Manager* on a Desktop with **Ubuntu 18.04** (20.04 does not support SDK installation, SAD)

## ROS - Melodic
- a nicely script made by jetsonhacks: https://github.com/jetsonhacks/installROS

### Catkin tools
- https://catkin-tools.readthedocs.io/en/latest/installing.html

### Open cv
```
sudo apt install libopencv-dev=3.2.0+dfsg-4ubuntu0.1
```

### all ros dependencies:
```rosdep install --from-paths src --ignore-src --rosdistro=melodic -y```

### python2.7 ros dep:
```
sudo apt-get install ros-melodic-trac-ik
```

## Python Packages:
- install numpy, scikit-image, scikit-learn: https://forums.developer.nvidia.com/t/how-to-install-numpy-scikit-image-scikit-learn-on-jetson-tx2/83819
- install opencv: https://qengineering.eu/install-opencv-4.5-on-jetson-nano.html 
	- ROS fixes: [fix /opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake](https://github.com/ros-perception/vision_opencv/issues/345)

## ZED
- please install the python packages and opencv in the way mentioned in previous section
- https://www.stereolabs.com/docs/installation/jetson/
- build zed_ros_wrapper: https://www.stereolabs.com/docs/ros/


> ⚠️ actual IP may depend on the configuration, but here is our config:
```
#export ROS_MASTER_URI=http://192.168.0.178:11311
export ROS_MASTER_URI=http://192.168.0.200:11311/
export ROS_IP=192.168.0.150
#export ROS_HOSTNAME=192.168.0.150
```

## ROS Melodic with Python3
https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html
