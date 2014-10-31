# Linux Debian, Ubuntu, Mint
Note: Tested on Mint 13, Ubuntu 14.04

## Install Python, Python-dev and PIP

     $ sudo apt-get install python2.7 python-dev python-pip

## Install/Upgrade dependencies

     $ sudo pip install --allow-all-external --allow-unverified PyGTKCodeBuffer numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer

## Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

     $ cd udev
     $ sudo cp 50-openmv.rules /etc/udev/rules.d/
     $ sudo udevadm control --reload-rules

The changes won't take effect until you've unplugged the OpenMV Cam from USB and plugged it back in again.

## Next: Examples

Next you'll probably want to try running the script [[Examples]].