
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

## WAM External PC
### ADLINK Box | Ubuntu 18.04 Melodic | libbarrett 2.0.0
- [EOL: May, 2023!!] ROS Melodic: https://wiki.ros.org/melodic/Installation/Ubuntu
- libbarrett (non-RT): https://git.barrett.com/software/libbarrett/-/tree/dev-2.0.0
- (*) PeakCAN (RT): https://www.peak-system.com/fileadmin/media/linux/index.htm
- barrett-ros-pkg (release-2.0.0): https://git.barrett.com/software/barrett-ros-pkg/-/tree/release-2.0.0
- RT kernel patch: https://stackoverflow.com/questions/51669724/install-rt-linux-patch-for-ubuntu
- download libbarrett 3.0.0, and manually install CAN and dependencies based on the bash scripts `$ cat install_dependencies.sh`

