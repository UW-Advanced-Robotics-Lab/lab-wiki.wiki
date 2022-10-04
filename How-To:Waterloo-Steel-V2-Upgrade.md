# Waterloo Steel V2 Upgrade

## ROS

## Kinetic --> Noetic

> 📓 based on [Clearpath tool scripts](https://github.com/clearpathrobotics/robot-backup) with full credits. Minor modification for our applications.

> ⚠️ If system aarch is entirely different, do not use the migration script but as a reference. 

#### Manual Migration Backup

1. Backing Up Remote Robot's core files with https://github.com/UW-Advanced-Robotics-Lab/uwarl-robot-backup
   - Pre-requisite: previous ssh remote access of the computer
   - Ex: (⚠️ Large) backing up summit-pc configuration: `bash backup.sh uwarl_summit summit@192.168.0.147 {passcode}`
   - Lightweight backup just the config necessary (`backup_without_home`)

2. Unpacking only: `bash unpacking.sh uwarl_summit`

#### Third Party Packages

1. (*) PeakCAN (RT + NETDEV_SUPPORT): https://www.peak-system.com/fileadmin/media/linux/index.htm



