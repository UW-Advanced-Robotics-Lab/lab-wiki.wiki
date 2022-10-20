# Waterloo Steel V2 Platform Instructions

[TOC]

<img src="resources/Waterloo_steel_arch_v2_final.jpg" alt="Hardware Architecture Diagram V2 Final"></img>

## Launch Instructions :construction:

1. Power on the robot, wait for computers to auto-boot

2. Check if default launch successful:

   ```bash
   # SSH into adlink mxe211 (summit)
   $ ssh uwarl@192.168.1.11
   
   # check if summit bringup is successful
   $ systemctl status --user roscorelaunch@summit_xl_bringup:summit_xl_complete.launch
   
   # stop/restart
   $ systemctl stop/restart --user roscorelaunch@summit_xl_bringup:summit_xl_complete.launch
   
   # [DEBUG]
   $ journalctl --user --user-unit=roscorelaunch@summit_xl_bringup:summit_xl_complete.launch.service > log.txt
   # [DEBUG] - Live Stream:
   $ journalctl --follow --user --user-unit=roscorelaunch@summit_xl_bringup:summit_xl_complete.launch.service
   ```

## Maintenance

### Manual Migration Backup :construction:

1. Backing Up Remote Robot's core files with https://github.com/UW-Advanced-Robotics-Lab/uwarl-robot-backup
   - Pre-requisite: previous ssh remote access of the computer
   - Ex: (⚠️ Large) backing up summit-pc configuration: `bash backup.sh uwarl_summit summit@192.168.0.147 {passcode}`
   - Lightweight backup just the config necessary (`backup_without_home`)

2. Unpacking only: `bash unpacking.sh uwarl_summit`



## Debug Tips

### PeakCAN:

- [Link to Linux Manual PDF](https://www.peak-system.com/fileadmin/media/linux/files/PCAN-Driver-Linux_UserMan_eng.pdf)

```bash
# check if loaded
$ sudo modprobe pcan
$ dmesg | grep pcan
	
# Check CAN interfaces configurations:
$	cat /etc/modprobe.d/pcan.conf
```

### PS Controller:

```bash
# check driver status
$ systemctl status ds4drv.service
```



## Scripts

### Git:

```bash
# list all repo under catkin_ws/src and their git status
$ find . -maxdepth 1 -type d -execdir sh -c 'cd {}; pwd ;git status; git remote -v; echo "----------\n\"' \;
# [uwarl-robot_configs] now in zshrc aliasing:
$ git-status-all
```

