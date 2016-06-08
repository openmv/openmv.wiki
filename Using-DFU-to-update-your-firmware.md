This guide covers how to use DFU update tools on Windows/Mac/Linux to update the firmware on your OpenMV Cam. You'll need to use DFU update tools to update your firmware if your OpenMV Cam's current firmware image is older than v1.4 or if you want to replace the entire firmware image along with the bootloader for firmware version v1.4 and beyond.

# Preparing your OpenMV Cam

Before you can use a DFU update tool to update your firmware you need to put your OpenMV Cam into DFU mode. You can do so by connecting the `BOOT` pin on your OpenMV Cam to either the `RST` pin or the `3.3V` pin. This will put your OpenMV Cam into DFU mode. Once your OpenMV Cam is in DFU mode you can then connect it to your computer.

# Windows

Once you connect your OpenMV Cam to your computer it will appear as a USB device named `STM Device in DFU Mode`. You can now use STM's [DfuSe](http://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-stm32080.html) tool to update the firmware.

Also, please download the latest firmware/IDE for your OpenMV Cam [here](https://github.com/openmv/openmv/releases). The firmware `dfu` file is at `firmware/OPENMV2/openmv.dfu` in the `openmv_win32_AMD64...` zip archive for windows.

To load the firmware image onto your OpenMV Cam open the `DfuSe Demo` application and click the `Choose...` button in the `Upgrade or Verify Action` menu box (do not click the `Choose...` button in the `Upload Action` menu box). Then choose the above firmware image dfu file to select it to be loaded onto your OpenMV Cam. Finally, click the `Upgrade` button once you are ready to start the firmware update process. After you've finished updating the firmware you can optionally verify it if you like by clicking the `Verify` button.

_The `Upload Action` menu box downloads the current firmware on your OpenMV Cam to a DFU file on your PC. It's name is a little bit of a misnomer._

_Note: For release v1.4 the firmware dfu file is called `firmware.dfu` versus `openmv.dfu`. For release v1.5 and onward the firmware will be called `openmv.dfu`._

# Mac

We don't have an easy DFU update solution for Mac right now. However, any DFU update tool should be able to re-program your OpenMV Cam.

Additionally, we have this [DFU Update Script](http://github.com/openmv/openmv/blob/master/usr/pydfu.py) which if you have [libusb installed](https://github.com/openmv/openmv/blob/master/usr/README.md) should be able to update the firmware for you.

If you install the [[Firmware Development]] then you can use the above DFU script in our build system process.

_Note: For release v1.4 the firmware dfu file is called `firmware.dfu` versus `openmv.dfu`. For release v1.5 and onward the firmware will be called `openmv.dfu`._

# Linux

We don't have an easy DFU update solution for Mac right now. However, any DFU update tool should be able to re-program your OpenMV Cam.

Additionally, we have this [DFU Update Script](http://github.com/openmv/openmv/blob/master/usr/pydfu.py) which if you have [libusb installed](https://github.com/openmv/openmv/blob/master/usr/README.md) should be able to update the firmware for you.

If you install the [[Firmware Development]] then you can use the above DFU script in our build system process.

_Note: For release v1.4 the firmware dfu file is called `firmware.dfu` versus `openmv.dfu`. For release v1.5 and onward the firmware will be called `openmv.dfu`._

# Finishing up

Once the firmware update is complete please remove your OpenMV Cam from your computer, remove the jumper attaching `BOOT` to `RST` or `3.3V` and then re-attach your OpenMV Cam to your computer. Your OpenMV Cam should then run it's built-in-self-test after which it will be ready to use.