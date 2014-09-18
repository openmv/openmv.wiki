You'll need to install some software on your computer before you can flash your OpenMV Cam.

# Linux

## Install libusb

If you haven't yet, install libusb:

     $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 

## Install dfu-util

Download the source gzip tarball, version 0.8 or higher, from [dfu-util.gnumonks.org](http://dfu-util.gnumonks.org/) then

     $ tar zxvf dfu-util-0.8.tar.gz
     $ cd dfu-util-0.8
     $ ./configure
     $ make
     $ sudo make install

## Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

     $ cd udev
     $ sudo cp 50-openmv.rules /etc/udev/rules.d/

The changes won't take effect until you've unplugged the OpenMV Cam from USB and plugged it back in again.

## Flashing the Camera

To flash the OpenMV Cam, unplug it from USB, hold down BOOT button, plug back in, then issue these commands:

     $ cd src
     $ make flash

If you see the following error it may be a permissions problem. 