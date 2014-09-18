# Flashing Firmware

## Install dfu-utils

You can install from distribution provided the dfu-util version supports DFU 1.1 (version 0.7+)

     $ sudo apt-get install dfu-util

Otherwise, download from [dfu-util.gnumonks.org](http://dfu-util.gnumonks.org/), run ```./configure && sudo make install```. If you see the following error, I have no idea what to do yet. :)

     configure: error: *** Required libusb-1.0 >= 1.0.0 not installed ***

## Install ARM toolchain

## Install an IDE