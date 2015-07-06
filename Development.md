##Hacking OpenMV
This page explains how to setup a development machine and start hacking OpenMV's code. Additionally, there's a few sections on the coding style, structure and components of the source code.

##Getting Started
Download the ARM GNU toolchain, the last tested toolchain release is [4.8-2014-q2](https://launchpad.net/gcc-arm-embedded/4.8/4.8-2014-q2-update/+download/gcc-arm-none-eabi-4_8-2014q2-20140609-linux.tar.bz2)

Extract the toolchain somewhere (for example in _/usr/local/_)     
`cd /usr/local/`    
`tar xf gcc-arm-none-eabi-x_x-xxxxqx-xxxxxxxx-linux.tar.bz2`

Add the toolchain bin folder to your PATH   
`echo "export PATH=$PATH:/usr/local/gcc-arm-none-eabi-4_8-2014q2/bin/" >> ~/.bashrc`

Install 32-bit libraries if needed, for example on Ubuntu 14     
`apt-get install libc6-i386`

Clone OpenMV's source code     
`git clone --recursive https://github.com/openmv/openmv.git`

Compile the firmware      
`cd openmv/src/ && make`

_Tested on Arch and Ubuntu 14.04.2_
##Coding Style


##Code structure