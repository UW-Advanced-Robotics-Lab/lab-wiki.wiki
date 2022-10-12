# Waterloo Steel V2 Upgrade [Archived]

## ROS

### Kinetic --> Noetic

> 📓 based on [Clearpath tool scripts](https://github.com/clearpathrobotics/robot-backup) with full credits. Minor modification for our applications.

> ⚠️ If system aarch is entirely different, do not use the migration script but as a reference. 



### Packages:

1. ackermann_msgs: `sudo apt-get install ros-noetic-ackermann-msgs`
2. Joy:  `sudo apt-get install ros-noetic-joy`
3. controller_manager
4. joint_limits_interface
5. ~~Lib manual hack (though its built for amd64)~~
   - ~~`sudo cp librobotnik_base_hw.so /usr/lib`~~
   - ~~`sudo cp -r robotnik_base_hw_lib /usr/include`~~

## Manual Migration Backup

1. Backing Up Remote Robot's core files with https://github.com/UW-Advanced-Robotics-Lab/uwarl-robot-backup
   - Pre-requisite: previous ssh remote access of the computer
   - Ex: (⚠️ Large) backing up summit-pc configuration: `bash backup.sh uwarl_summit summit@192.168.0.147 {passcode}`
   - Lightweight backup just the config necessary (`backup_without_home`)

2. Unpacking only: `bash unpacking.sh uwarl_summit`

## Third Party Packages

### PeakCAN (RT + NO_ETDEV_SUPPORT): [Linux User Manual](https://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf)

> :question: TODO: is netdev required for WAM?

1. Download driver: `$ wget https://www.peak-system.com/fileadmin/media/linux/files/peak-linux-driver-8.15.2.tar.gz`

2. Untar: `$ tar -xzf peak-linux-driver-8.15.2.tar.gz` 

3. Build non-RT binaries: `$ cd peak-linux-driver-8.15.2  && make clean && make`

   > ⚠️ for RT, please specify kernel patching methods (RTAI/Xenomai/RTAI) [Refer Instruction](https://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf)

4. Install: `$ sudo make install`

5. Configure PC CAN interfaces `$ cat /etc/modprobe.d/pcan.conf`:

   ```
   #### Below is the configuration found from summit-PC: ###
   # pcan - automatic made entry, begin --------
   # if required add options and remove comment 
   # options pcan type=isa,sp
   install pcan modprobe --ignore-install pcan
   # pcan - automatic made entry, end ----------
   ```

6. driver loading; `$ sudo modprobe pcan`

7. check if loaded: `$ dmesg | grep pcan`

   - > 🟠 If dmseg failed: operation note permitted

     - unlock restriction from non-root `$ sudo sysctl kernel.dmesg_restrict=0`

### Custom Config

#### CAN Controller:

setup `60-can.rules` for robotnik summit CAN controller 

1. `git clone https://github.com/UW-Advanced-Robotics-Lab/uwarl-robot-backup`
2. `$ cd uwarl-robot-backup/uwarl_summit_specific` 
3. `$ sudo cp reset_can_non_xenomai.sh /bin` 
4. `$ sudo cp rules.d.summit_bak/60-can.rules /etc/udev/rules.d`

#### Boot/Startup Scripts

1. Auto-login: `sudo systemctl edit getty@ttyX` with X=1,2,3,4

   Add : 
   ```bash
   [Service] 
   ExecStart= 
   ExecStart=-/sbin/agetty --autologin root --noclear %I 38400 linux
   
   [Service] 
   ExecStart= 
   ExecStart=-/sbin/agetty --autologin uwarl-orin --noclear %I 38400 linux
   ```

   Change username to root in X=1 and summit / uwarl-orin in X = [2, 3, 4]

   Save, exit, then:

   ```bash
   systemctl enable getty@ttyX.service
   ```

   

## PX4 Flight Controller (Chassis IMU)

- Setup: https://docs.px4.io/main/en/dev_setup/building_px4.html

  > ⚠️ Ubuntu 20.04 has to build inside docker, follow: https://docs.px4.io/main/en/flight_controller/raspberry_pi_pilotpi_ubuntu_server.html#alternative-build-method-for-arm64-using-docker

  - Reboot

    > 🛑 Stopped installation, cuz Orin is arm64/v8, which is not yet supported

## PS Controller (Sony)

- https://github.com/RobotnikAutomation/robotnik_pad

  - ds4drv automatic install: `sudo ./ds4drv-install.sh`

  - This step includes the `udev` file

  - Check service: `$ systemctl status ds4drv.service`

    

## Axis Camera 

- Noetic ROS : https://wiki.ros.org/axis_camera
  - Github: https://github.com/ros-drivers/axis_camera/tree/noetic-devel

## Inside Summit PC

- `/etc/udev/rules.d` contains:

  - ```
    45-pcan.rules    50-pixhawk.rules  60-can.rules             99-hid.rules
    50-ds4drv.rules  56-orbbec.rules   90-persistent-usb.rules  99-realsense-libusb.rules
    ```

  - `60-can.rules` is a custom rules direct to a local bin file `/bin/reset_can_non_xenomai.sh` 
  
  - `50-ds4drv.rules`  is a Sony Computer Entertainment Wireless Controller
  
  - `50-pixhawk.rules` Pixhawk Flight Controller USB port: 
  
  - > :green_heart: Hence, we only need `60-can.rules` for CAN and `50-ds4drv.rules` for wireless controller

- 
