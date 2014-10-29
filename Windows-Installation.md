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

## Install vte

TBD

## Install gtksourceview2

TBD

## Install PyUSB and libusb

Download the latest version of PyUSB from: [[http://sourceforge.net/projects/pyusb/files/]]. Then, unzip the file. Finally, from the command line, run:

```
c:\python27\python.exe setup.py install
```

Then download and install libusb-win32 from: [[http://sourceforge.net/projects/libusb-win32/files/]]

## Install Git for Windows

[[https://windows.github.com]]

## Get the Software With Git

Go to the main repository [[https://github.com/iabdalkader/openmv]] and click the _Clone In Desktop_ button.

## Install STM32 VCP Driver

Download and install the STM32 Virtual Com Port driver from: [[http://www.st.com/web/en/catalog/tools/PF257938
]]

## Running the IDE

Right click the ```openmv-ide.py``` file in ```openmv\usr\``` and select ```Open with...``` and then select Python and check the box that tells Windows to always use Python to open this file type. After that you can double-click the ```openmv-ide.py``` file.

If you don't see Python listed, check your path and installation.

You can also run from the command shell (cmd.exe).  Just run ```python openmv-ide.py```

## Next: Examples

Next you'll probably want to try running the script [[Examples]].