### Pre-Requisites
* The virtual machine can be powered on but you must reboot so it is aware of the size change.

* Ensure that the virtual machine is not running on snapshots, as this prevents the disk from being extended.

* The guest OS that is on the virtual machine determines which method to use when increasing the disk size.

***

### Expanding VM disk in settings
1. Open up VSphere
2. Right-click the virutal machine
3. Click "Edit Settings"
4. Select "Hard Disk"
5. Increase the size of the disk

***

### Commands
#### Linux
1. sudo cfdisk
   1. select the correct partition (probably sda3) 
   2. select resize 
   3. select write 
   4. confirm write
   5. quit
2. sudo pvresize /dev/sda3
3. Extend LVM
4. Ubuntu installer default: 
5. sudo lvextend -l +100%FREE “/dev/ubuntu-vg/ubuntu-lv”
6. Oracle Linux installer default:
7. sudo lvextend -l +100%FREE “/dev/ol/root”
8. Resize FS
9. Ubuntu: sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
10. Oracle Linux: sudo xfs_growfs /
11. sudo df -h

#### Windows
1. Disk Management
2. Computer Management
3. Right-Click on "Volume"
4. click on "Extend Volume"
5. Instead of rebooting
    1. In Computer Management
    2. Right-Click "Disk Manageent"
    3. Click "Rescan Disks"