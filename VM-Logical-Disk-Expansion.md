### Commands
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