# Introduction
For windows is quite easy, just download PP2CAN software and run it...
With Linux what you have to do is 
1. Get copy of this repo `git clone https://github.com/canlab-cz/triple`
2. Compile using `make`

This driver uses CDC-ACM driver for communication with our device, so please make sure that correct driver has been loaded...


`dmesg`
![](https://github.com/canlab-cz/triple/blob/master/doc/img/dmesg_cdc.jpg)

# Script description
For easier setup at boot or at runtime you can use prepared scripts.
## Starting script (start.sh)
* `#sudo cp usb2cansocketcan.ko /lib/modules/$(uname -r)/kernel/drivers/net/can` (for debug)
* `sudo depmod -a`
* `sudo modprobe usb2cansocketcan`
* `sudo ./tripled_64 -s250 ttyACM0 can0`
* `sudo sudo ip link set can0 up qlen 1000`

## Ending script (end.sh)
* `sudo pkill -2 tripled_64`
* `sleep 0.2`
* `sudo rmmod usb2cansocketcan`
* `#rm /lib/modules/$(uname -r)/kernel/drivers/net/can/usb2cansocketcan.ko` (for debug)

## boot.sh
//TODO
## rm_boot.sh
//TODO

