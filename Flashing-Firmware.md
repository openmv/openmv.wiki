Before you can flash the camera, be sure to follow the [[Getting Started]] guide to install the necessary software on your desktop/laptop.

# Get the Software

Obtain a copy of the OpenMV Cam repository. For example:

      $ git clone https://github.com/iabdalkader/openmv

The official binary is in openmv/bin.  Now you can either flash from the IDE, or flash manually.

# Flashing From The IDE

If you want to flash the board using the OpenMV IDE, use these directions.

Launch the openmv-ide.py in openmv/usr. To flash new firmware:

  * Click the connect button to connect to the camera
  * Click the up arrow button to flash new firmware
  * Select the binary from the file open dialog and click ok
  * After about a minute, the flashing will complete and the board will reset.

And you're done!

# Manually Flashing

If you want to flash the board manually instead of through the IDE follow these directions.

Plug in the device to USB.  While jumpering BOT (BOOT0) and VCC on the Debug header, press the reset button on the front of the camera.

If you're using Linux, check that the device is in DFU:

      $ lsusb
      ...
      Bus 006 Device 003: ID 0483:df11 SGS Thomson Microelectronics STM Device in DFU Mode

Now you can either install the official binary or make a binary from source and flash it.

## Install Official Binary

Run make in the openmv/bin directory. For Linux, that's ```$ cd openmv/bin; make```. Next you should see the following:

```
dfu-util -d 0483:df11 -c 1 -i 0 -a 0 -s 0x08000000 -D openmv.bin
dfu-util 0.8

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2014 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to dfu-util@lists.gnumonks.org

dfu-util: Invalid DFU suffix signature
dfu-util: A valid DFU suffix will be required in a future dfu-util release!!!
Opening DFU capable USB device...
ID 0483:df11
Run-time device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Setting #0 ...
Determining device status: state = dfuERROR, status = 10
dfuERROR, clearing status
Determining device status: state = dfuIDLE, status = 0
dfuIDLE, continuing
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading to address = 0x08000000, size = 521832
Download	[=========================] 100%       521832 bytes
Download done.
File downloaded successfully
```
And you're done!

## Install From Source

Alternatively, you can compile a binary from source. Change your directory to openmv/src and run the make command. Assuming it completes successfully, issue the ```make flash``` command to flash the device.

And you're done!