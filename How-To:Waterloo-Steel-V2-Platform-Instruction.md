# Waterloo Steel V2 Upgrade [Archived]

[TOC]

## Launch Instructions :construction:

1. Power on the robot, wait for computers to auto-boot
2. TODO - :construction_worker:@jack

<a href="resources/Hardware_Architecture_v2_final_(high-res).pdf"><img src="resources/Waterloo_steel_arch_v2_final.jpg" alt="Hardware Architecture Diagram V2 Final"></img></a>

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

