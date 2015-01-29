# Linux Debian, Ubuntu, Mint
Note: Tested on Mint 13, Ubuntu 14.04

## Download the latest stable release
[https://github.com/iabdalkader/openmv/releases](https://github.com/iabdalkader/openmv/releases)

## Install Python

     $ sudo apt-get install python2.7 python-dev python-pip

## Install dependencies

     $ sudo pip install --allow-all-external --allow-unverified PyGTKCodeBuffer numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer

## Install libusb

     $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 

## Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

     $ cd udev
     $ sudo cp 50-openmv.rules /etc/udev/rules.d/
     $ sudo udevadm control --reload-rules

## Update the firmware
* Connect the camera to USB-2.0 port
* Start the IDE and connect to the camera.
* Use the built-in DFU uploader to update the firmware.
      
  ![](https://raw.githubusercontent.com/iabdalkader/openmv/master/imgs/firmware_update.png)

## Next: Examples

Next you'll probably want to try running the script [[Examples]].