Before you can flash the camera, be sure to follow the [[Getting Started]] guide to install the necessary software.

Next obtain a copy of the OpenMV Cam repository. For example:

      $ git clone https://github.com/iabdalkader/openmv

The official binary is in openmv/bin. First, on the Debug header, connect "BOT" (BOOT0) on the Debug header with VCC and press the RESET button. You can verify the board is in DFU mode by running lsusb and looking for the following:

      $ lsusb
      ...
      Bus 006 Device 117: ID 0483:df11 SGS Thomson Microelectronics STM Device in DFU Mode

Then, flash the official binary by changing your directory to bin and running make:

      $ cd openmv/bin
      $ make flash