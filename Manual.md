# Introduction
Until now we provided only Windows support for our adapters, but few people every year asks for Linux support. So we implemented SocketCAN driver under Linux for the newest adapter USB2CAN Triple. With this driver you can bring up tree available CAN ports as individual network interfaces and treat them as network interfaces as well. This makes it easy to use, on user level with currently available software with SocketCAN support(see 3rd-side software),as well as on developemnt level using socket API... (see Development)

//TODO
Our new adapter also supports CAN FD protocol on port 3, but there is not much existing tools to work with CAN FD messages. This feature can be tested with custom apps or example provided within this repo. 

This driver doesn't support all features of out adapter, because of restriction of network interface like approach in Linux operating system. This means that some counters and feature like "Trigger/Marker" cannot be used. HW counters report from adapter is ignored in kernel, which has his own counters and so on with other diagnostic features. These features can be used in custom app, but not in context of SocketCAN driver.

# Getting started
Using Windows is quite easy, just download PP2CAN software  from our [website](https://rs.canlab.cz/?q=en/node/72) and run it...
With Linux what you have to do is 
1. Get copy of this repo `git clone https://github.com/canlab-cz/triple`
2. Compile using `make`

This driver uses CDC-ACM driver for communication with our device, so please make sure that correct driver has been loaded...

![](https://github.com/canlab-cz/triple/blob/master/doc/img/dmesg_cdc.jpg)

# Usage
If you compiled provided source code and connected adapter to PC, you can start receive and transmit messages to CAN bus using either console applications like cansend, cansniff, candump, etc., or GUI-based apps like CANDevStudio, Wireshark (RX only), Cangaroo...

## Script description
For easier setup at boot or at runtime you can use prepared scripts.

#### start.sh
Basic script allows you to setup can interface on port 0 using triple HW at predefined speed of 250k. It does so by copying and loading module into kernel and starting userspace deamon with specified speed and then setting interface up using ip tool.

#### end.sh
To kill deamon and unload module from kernel run `sh ./start.sh`or type following

#### boot.sh
Boot scripts are provided for SystemVInit and for SystemD managers. This feature is not tested thoroughly as well as most of this driver :) . 

#### rm_boot.sh
These scripts allows you remove auto boot configs.

# Development
For windows you can buy X2CAN API for development, in case of interest write to info@canlab.cz.

In Linux SocketCAN allows you to use traditional sockets to communicate over CAN bus. So it's same task as for example writing client/server for TCP/UDP communication.

Examples: 

# 3rd-side software

# Technical specification
[Terminal block example](https://cz.farnell.com/imo-precision-controls/20-1550m-8-e/tb-pluggable-8pos-28-16awg/dp/2575220)
