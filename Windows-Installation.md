# Windows - Under Construction

## Install Python 2.7

Two important notes before you install Python 2.7 from: [[https://www.python.org/downloads/]].

* Be sure to get the appropriate 32-bit or 64-bit version for your computer.
* Manually choose to install Python on your path when selecting components to install.

Now go ahead and download and install Python. You may also find this guide useful for installing pip: [[http://docs.python-guide.org/en/latest/starting/install/win/]]

## Install Numpy, Pillow, and pySerial

Download Python 2.7, x64 or x86 binary installers for these packages here: [[http://www.lfd.uci.edu/~gohlke/pythonlibs/]]

## Install PyGTK

Download and install the PyGTK installer for windows from: [[http://www.pygtk.org/downloads.html]]

## Install PyUSB and libusb

Download the latest version of PyUSB from: [[http://sourceforge.net/projects/pyusb/files/]]. Then, unzip the file. Finally, from the command line, run:

```
c:\python27\python.exe setup.py install
```

Then download and install libusb-win32 from: [[http://sourceforge.net/projects/libusb-win32/files/]]

## Install VCP Driver

Follow the Micro Python board setup guide [[http://micropython.org/static/doc/Micro-Python-Windows-setup.pdf Micro-Python-Windows-setup.pdf]] which basically says to open the device manager, find the "Pyboard Virtual Comm Port" device, right click and update the comm port driver, select to browse your computer, and tell Windows to look on the actual mass storage device for the OpenMV Cam (there's a .inf file that is used).

## Running the IDE

Right click the ```openmv-ide.py``` file in ```openmv\usr\``` and select ```Open with...``` and then select Python and check the box that tells Windows to always use Python to open this file type. After that you can double-click the ```openmv-ide.py``` file.

If you don't see Python listed, check your path and installation.

You can also run from the command shell (cmd.exe).  Just run ```python openmv-ide.py```

## Next: Examples

Next you'll probably want to try running the script [[Examples]].