##Hacking OpenMV
This page explains how to setup a development machine and start hacking OpenMV's code. Additionally, there's a few sections on the coding style, structure and components of the source code.

##Getting Started
Download the ARM GNU toolchain, the last tested toolchain release is [4.8-2014-q2](https://launchpad.net/gcc-arm-embedded/4.8/4.8-2014-q2-update/+download/gcc-arm-none-eabi-4_8-2014q2-20140609-linux.tar.bz2)

Extract the toolchain somewhere (for example /usr/local/arm-none-eabi) and add it to your PATH     
`cd /usr/local/arm-none-eabi`    
`tar xf gcc-arm-none-eabi-x_x-xxxxqx-xxxxxxxx-linux.tar.bz2`

Checkout OpenMV's source code     
`git clone --recursive https://github.com/iabdalkader/openmv.git`

Compile the firmware      
`cd openmv/src/ && make`

##Coding Style


##Code structure