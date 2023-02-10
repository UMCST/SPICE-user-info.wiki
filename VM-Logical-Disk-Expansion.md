### Commands
* sudo cfdisk

  * select the correct partition (probably sda3) 
  * select resize 
  * select write 
  * confirm write
  * quit
* sudo pvresize /dev/sda3
* Extend LVM
* Ubuntu installer default: 
* sudo lvextend -l +100%FREE “/dev/ubuntu-vg/ubuntu-lv”
* Oracle Linux installer default:
* sudo lvextend -l +100%FREE “/dev/ol/root”
* Resize FS
* Ubuntu: sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
* Oracle Linux: sudo xfs_growfs /
* sudo df -h