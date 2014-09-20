Before you can flash the camera, be sure to follow the [[Getting Started]] guide to install the necessary software.

To flash the OpenMV Cam:

* Get a copy of the OpenMV repository and store in openmv

      $ git clone https://github.com/iabdalkader/openmv

* Connect "BOT" (BOOT0) on the Debug header with VCC
* Press RESET
* Verify the board is in DFU mode with lsusb. You should see:

      $ lsusb
      ...
      Bus 006 Device 117: ID 0483:df11 SGS Thomson Microelectronics STM Device in DFU Mode

* To flash the official binary, 

      $ cd openmv/bin
      $ make flash

* Otherwise, to flash custom code,

      $ cd openmv/src
      $ make flash