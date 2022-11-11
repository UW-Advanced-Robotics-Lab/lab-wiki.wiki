> ⚠️ Last updated: Sept. 21, 2022

# Recommended Tool-sets:
## oh-my-zsh
- install zsh first `sudo apt install zsh`
- https://github.com/ohmyzsh/ohmyzsh

## tmux
- https://linuxize.com/post/getting-started-with-tmux/
- Pretty/Easy-to-use Custom Mod: https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/ (except ctrl-b mod)

## Fan-Control
- https://github.com/yqlbu/fan-control

# Jetson Links:
- [Wiki - Jetson ZOO](https://elinux.org/Jetson_Zoo): guide to everything that has to be installed manually, add-on packages on NVIDIA Jetson



----
# JETSON AGX ORIN [uwarl-orin]:
- [Review page from Jetson Hacks](https://jetsonhacks.com/2022/04/04/nvidia-jetson-agx-orin-developer-kit/)
> Jetson AGX Orin delivers a 3-6X performance gain over Jetson AGX Xavier.
> 1.5-2X boost for the CPU, 4X GPU cores --> 3-10X Boost comparing to Xavier
- [Docs/Jetson/DeveloperGuide](https://docs.nvidia.com/jetson/archives/r34.1/DeveloperGuide/text/SO/JetsonAgxOrin.html)
    - Bootloader and NVMe
    - [Jetson Linux Real-Time Kernel Package](https://docs.nvidia.com/jetson/archives/r34.1/DeveloperGuide/text/SD/Kernel/KernelCustomization.html#using-the-jetson-linux-real-time-kernel-package)
- **Ubuntu 20.04** , **12 core**, **32MB DDR5 Memory**

## NVMe SSD Installation & bootsetup
1. Partition NVMe into swap / boot / filesystems
2. setup for direct booting: https://jetsonhacks.com/2020/05/29/jetson-xavier-nx-run-from-ssd/

> :warning: To upgrade OS, you need to copy from ssd/boot to emmc/boot:
>
> ```bash
> sudo mount /dev/mmcblk0p1 /mnt
> cp -r /boot/* /mnt/boot/
> ```
>
> - Because, the system boot from emmc and is directed to nvme by service, hence, local modification of boot on nvme would not affect the OS at all. Hence a reverse sync by copying over is required.



## Kernel

- https://developer.ridgerun.com/wiki/index.php/NVIDIA_Jetson_Orin/JetPack_5.0.2/Compiling_Code/Kernel
- 



----
# JETSON TX2 [VISION - ARUCO]:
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
- https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html

