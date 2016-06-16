# Quick Start
Plug the camera into your computer's USB port. If everything is okay, you should see the **green** LED blinking quickly (indicating the bootloader is running) followed by the **blue** LED blinking in a heartbeat pattern.
 
 ![](https://raw.githubusercontent.com/openmv/openmv/master/imgs/cam_usb.jpeg)

Occasionally the **red** LED turns on, which means the internal flash filesystem is dirty or being flushed, it's safe to ignore it. If you don't see the **blue** LED heartbeat, [contact us](mailto:openmv@openmv.io) for help.

## Installing and Running the OpenMV IDE   
* Download the latest stable [release](https://github.com/openmv/openmv/releases/latest), which includes the source code, firmware images and IDE.

* On Linux, install the udev rules file, also included in the release, for example:

 `sudo cp openmv/udev/50-openmv.rules /etc/udev/rules.d/`   
 `sudo udevadm control --reload-rules`

* On Windows, wait for the camera to show up as a mass storage device, then use the openmv.inf file to update the driver. For more info see [Using pyboard with Windows](http://micropython.org/resources/Micro-Python-Windows-setup.pdf).

## Updating the firmware
If you need to update the firmware, follow these steps.

### Using the built-in CDC bootloader

To update the firmware using the built-in bootloader follow these steps:

* Plug in the OpenMV Cam to a USB port.
* Use the IDE built-in bootloader from the Tools menu, to update the firmware.   
* Upload the main firmware image located in `openmv/firmware/OPENMV2/firmware.bin`
 
![](https://raw.githubusercontent.com/openmv/openmv/master/imgs/firmware_update.png)

### Using DFU

The OpenMV camera can Not be bricked, however, if something goes wrong, you could always upload the bootloader and/or firmware manually by following these steps:

* Connect BOOT to RST (or VOUT) using a jumper.  
 
![](https://raw.githubusercontent.com/openmv/openmv/master/imgs/boot_jumper.jpeg)

* Plug in the OpenMV Cam to a USB port.
* Go to the `openmv/src` directory and use one of the following commands:

 * To upload the bootloader   
 `make flash_boot`

 * To upload the main firmware image   
 `make flash_image`

 * To flash the bootloader and the main firmware images   
 `make flash_dfu`

* Remove the jumper and reset the board.

![](https://raw.githubusercontent.com/openmv/openmv/master/imgs/dfu.png)

_Note: This only works on Linux using our DFU script. On Windows, ST provides DFU drivers and a GUI util ([DfuSe](http://www.st.com/web/en/catalog/tools/FM147/CL1794/SC961/SS1533/PF257916))._

## Development
For development, clone the repository:   
`git clone --recursive https://github.com/openmv/openmv.git`

If you already cloned the repo without the --recursive flag, then do this:   
`rm -rf src/micropython`    
`git submodule update --init --recursive`

## Next: Examples
Next you'll probably want to try running the script [[Examples]].