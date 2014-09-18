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

If you see the following error:

     configure: error: *** Required libusb-1.0 >= 1.0.0 not installed ***

Then you'll have to define where libusb lives, first:

     $ export USB_CFLAGS="-I/usr/include/libusb-1.0"
     $ export USB_LIBS="-L/usr/lib/x86_64-linux-gnu -lusb-1.0"
     $ ./configure

Continue with the installation

     $ make
     $ sudo make install

## Flashing the Camera

To flash the OpenMV Cam, unplug it from USB, hold down BOOT button, plug back in, then run:

    dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000 -D filename