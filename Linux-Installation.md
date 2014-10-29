# Linux Debian, Ubuntu, Mint
Note: Tested on Mint 13

## Install Python 2.7

     $ sudo apt-get install python2.7

## Install libusb

     $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 

## Install numpy, PySerial, PIL

     $ sudo apt-get install python-numpy python-serial python-imaging

## Install Python PIP

     $ sudo apt-get install python-pip

## Install PyUSB

     $ sudo pip install pyusb

If you are getting the following error:

       Could not find a version that satisfies the requirement pyusb (from versions: 1.0.0a2, 1.0.0a2, 1.0.0a3, 1.0.0a3, 1.0.0b1)

Then use the --pre flag instead.. It tells pip to accept pre-release (alpha, beta) versions.

     $ sudo pip install --pre pyusb

## Install vte

     $ sudo apt-get install python-vte

## Install gtksourceview2

     $ sudo apt-get install python-gtksourceview2

## Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

     $ cd udev
     $ sudo cp 50-openmv.rules /etc/udev/rules.d/
     $ sudo udevadm control --reload-rules

The changes won't take effect until you've unplugged the OpenMV Cam from USB and plugged it back in again.

## Next: Examples

Next you'll probably want to try running the script [[Examples]].