# HW 
Adapter [USB2CAN Triple](http://www.rs.canlab.cz/?q=cs/node/123) contains 3x CAN interfaces from wich one (port 3) is CAN FD compatible. Ports 1 and 2 are high speed (ISO 11898-2:2016). 
![USB2CAN](http://www.rs.canlab.cz/sites/default/files/USB2CAN%20TRIPLE.png)
## Pinout
1. CAN1 low
2. CAN1 high
3. GND
4. CAN2 low
5. CAN2 high
6. Trigger/marker
7. CAN3 low (CAN FD)
8. CAN3 high (CAN FD)

## LED
1.	Power
2.	CAN1 Green-activity / Red-Error
3.	CAN2 Green-activity / Red-Error
4.	CAN3 Green-activity / Red-Error

![Pinout](http://www.rs.canlab.cz/sites/default/files/USB2CANTRIPLEPINOUT.png)
# SW support
Software for windows is in third version, same for HW. Older version has been tested in real conditions and proved to be reliable, but there is always place for improvement.

Older versions :
* [PP2CAN HW](http://www.rs.canlab.cz/?q=cs/pp2can_hardware) (parallel port)
* [USB2CAN](http://www.rs.canlab.cz/?q=cs/usb2can_interface)

## Linux
![schema](https://github.com/canlab-cz/triple/blob/master/doc/img/driver.jpg)

Linux driver is still in development, so please be patient :).
* CAN FD not supported yet
* only one CAN port can send data.

This repo contains driver, userspace deamon. To make it work at runtime or at boot examine provided scripts and wiki manual.

Our recommendation for simulation and analysis tools: 
* [can-utils](https://github.com/linux-can/can-utils) (tui)
* [CANdevStudio](https://github.com/GENIVI/CANdevStudio) (gui-qt5)
* [cangaroo](https://github.com/HubertD/cangaroo) (gui-qt)

## Windows
Windows PP2CAN software provides full functionality included CAN FD (port 3) and tools for communication analysis, data generation, system tools ...
* [latest release](http://www.canlab.cz/pages/download/PP2CAN_setup_3006.zip)
* [other releases](http://www.rs.canlab.cz/?q=cs/node/51)(CAN FD compatible >= 3.000)

PP2CAN software manual 
* [czech](http://rs.canlab.cz/sites/default/files/SW%20PP2CAN.pdf)
* [english](http://rs.canlab.cz/sites/default/files/SW%20PP2CAN%20EN.pdf)

## Additional Information:

*   [SocketCAN Documentation (Linux Kernel)](https://www.kernel.org/doc/Documentation/networking/can.txt)
*   [Elinux.org CAN Bus Page](http://elinux.org/CAN_Bus)