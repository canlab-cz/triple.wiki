# Introduction

# Getting started
For windows is quite easy, just download PP2CAN software and run it...
With Linux what you have to do is 
1. Get copy of this repo `git clone https://github.com/canlab-cz/triple`
2. Compile using `make`

This driver uses CDC-ACM driver for communication with our device, so please make sure that correct driver has been loaded...
`dmesg`
![](https://github.com/canlab-cz/triple/blob/master/doc/img/dmesg_cdc.jpg)

# Usage

# Development

# 3rd side software

# Script description
For easier setup at boot or at runtime you can use prepared scripts.

## Starting script (start.sh)
Basic script allows you to setup can interface on port 0 using triple HW at predefined speed of 250k. It does so by copying and loading module into kernel and starting userspace deamon with specified speed and then setting interface up using ip tool.

## Ending script (end.sh)
To kill deamon and unload module from kernel run `sh ./start.sh`or type following

## boot.sh
//TODO

## rm_boot.sh
//TODO

