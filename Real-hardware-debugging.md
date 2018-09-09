Welcome to the THUNDERSTORM wiki!
#### Run kernel on real hardware without external drive
- To run THUNDERSTORM, make sure that GRUB2 bootloader is installed
- Copy next code to `/etc/grub.d/40_custom` : 
```
#this must be in /etc/grub.d/40_custom

menuentry "THUNDERSTORM 0.0 Embedded system" {
	insmod progress
	#set PATH it manually
	PATH=/home/igor/THUNDERSTORM
	multiboot2 $PATH/boot/THkernel
	boot
}
```
- change PATH to your path to THUNDERSTORM
- run `grub-mkconfig -o /boot/grub/grub.cfg`
- reboot to THUNDERSTORM!
###### If you have com port you will see debug output in the first COM (default baud 115200)
###### If you have problems with output to display, try to change resolution in kernel configuration 
(640x480 is recommended)
###### See error messages/ kernel panic ? Try to slow down output with setting `kpause()` where appropriate