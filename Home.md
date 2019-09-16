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
## Linux
This repo contains driver, userspace deamon. To make it workt at runtime or at boot examine provided scripts and wiki.
## Windows
Windows PP2CAN software provides tools for communication analysis, data generation, system tools and others.
* [latest release](http://www.canlab.cz/pages/download/PP2CAN_setup_3006.zip)
* [other releases](http://www.rs.canlab.cz/?q=cs/node/51)(CAN FD compatible >= 3.000)
