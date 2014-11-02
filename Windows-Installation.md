# Windows - Under Construction

## Install Python 2.7

_Make sure you check "Add Python.exe to Path"_

[http://python.org/ftp/python/2.7.6/python-2.7.6.msi](http://python.org/ftp/python/2.7.6/python-2.7.6.msi)

## Install Pip
Download the get-pip.py script

[https://raw.github.com/pypa/pip/master/contrib/get-pip.py](https://raw.github.com/pypa/pip/master/contrib/get-pip.py)

Run the following commands

`C:\>python get-pip.py`

`C:\>python Python27/Tools/scripts/win_add2path.py`

You may also find this [guide](http://docs.python-guide.org/en/latest/starting/install/win/) useful for installing Python/pip: 

## Install all-in-one PyGTK installer

[http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.22/pygtk-all-in-one-2.22.6.win32-py2.7.msi](http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.22/pygtk-all-in-one-2.22.6.win32-py2.7.msi)

## Install dependencies
Download the Microsoft Visual C++ Compiler for Python 2.7

[aka.ms/vcpython27](aka.ms/vcpython27)

Install dependencies using pip

`C:\> python -m pip install --allow-all-external --allow-unverified PyGTKCodeBuffer numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer`

## Install PyUSB and libusb

Download the latest version of PyUSB from: [[http://sourceforge.net/projects/pyusb/files/]]. Then, unzip the file. Finally, from the command line, run:

```
c:\python27\python.exe setup.py install
```

Then download and install libusb-win32 from: [[http://sourceforge.net/projects/libusb-win32/files/]]

## Install VCP Driver

Follow the Micro Python board setup guide [[http://micropython.org/static/doc/Micro-Python-Windows-setup.pdf Micro-Python-Windows-setup.pdf]] which basically says to open the device manager, find the "Pyboard Virtual Comm Port" device, right click and update the comm port driver, select to browse your computer, and tell Windows to look on the actual mass storage device for the OpenMV Cam (there's a .inf file that is used).

## Download and extract the latest stable release

[https://github.com/iabdalkader/openmv/releases](https://github.com/iabdalkader/openmv/releases)

## Running the IDE

Right click the ```openmv-ide.py``` file in ```openmv\usr\``` and select ```Open with...``` and then select Python and check the box that tells Windows to always use Python to open this file type. After that you can double-click the ```openmv-ide.py``` file.

If you don't see Python listed, check your path and installation.

You can also run from the command shell (cmd.exe).  Just run ```python openmv-ide.py```

## Next: Examples

Next you'll probably want to try running the script [[Examples]].