_Note: There's a standalone package attached to the latest [release](https://github.com/iabdalkader/openmv/releases/latest), tested on Arch Linux 64-bit, Ubuntu 14.04.2 (LTS) 64-bit, Linux Mint 17.2 64-bit. Use DfuSe to update the firmware image included with the installer located in `C:\ProgramFiles\OpenMV\firmware\openmv.dfu`, the following instructions are for installing from scratch._

## Download the latest release
[https://github.com/openmv/openmv/releases](https://github.com/iabdalkader/openmv/releases)

## Install Python 2.7

`sudo apt-get install python2.7 python-dev python-pip`

## Install libusb

`sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev`

## Install IDE dependencies

`sudo apt-get install python-gtksourceview2`    
`sudo pip install numpy pyserial==2.7 pyusb==1.0.0b2 Pillow`

## Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

`cd openmv/udev`    
`sudo cp 50-openmv.rules /etc/udev/rules.d/`    
`sudo udevadm control --reload-rules`    

## Update the firmware
* Connect the camera to USB-2.0 port.
* Start the IDE and connect to the camera.
* Use the built-in DFU uploader to update the firmware.    

![](https://raw.githubusercontent.com/iabdalkader/openmv/master/imgs/firmware_update.png)

## Next: Examples

Next you'll probably want to try running the script [[Examples]].