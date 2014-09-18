You'll need to install some software on your computer before you can flash your OpenMV Cam.

# Linux

## Install dfu-utils

You can install from distribution provided the dfu-util version supports DFU 1.1 (version 0.7+)

     $ sudo apt-get install dfu-util

Otherwise, download from [dfu-util.gnumonks.org](http://dfu-util.gnumonks.org/), run ```./configure && sudo make install```. If you see the following error, I have no idea what to do yet. :)

     configure: error: *** Required libusb-1.0 >= 1.0.0 not installed ***

## Flashing the Camera

To flash the OpenMV Cam, unplug it from USB, hold down BOOT button, plug back in, then run:

    dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000 -D _firmware_