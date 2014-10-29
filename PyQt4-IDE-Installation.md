# Summary
The following modules are required for the PyQt4 IDE:
* ConfigParser
* PyQt4
* pySerial
* PyUSB
* numpy

You also need:
* libusb for your platform

# Linux
(Tested on Linux Mint 13)

The following commands will install the above modules on Debian, Ubuntu, Mint, etc.:
```
$ sudo apt-get install python-2.7 pip python-qt4
$ sudo apt-get install python-pip python-numpy python-serial
$ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 
$ sudo pip install pyusb
```
if the pyusb install complains, try this:
```
$ sudo pip install --pre pyusb
```

# MacOS X
(tested on Mavericks)

Install homebrew and Python: 
http://docs.python-guide.org/en/latest/starting/install/osx/

```
% brew install python
% brew install pyqt
% pip install pyserial
% pip install --pre pyusb
% pip install numpy
```
# Windows
(not fully tested yet)

Install the latest Python 2.7: https://www.python.org/downloads/.

Install Numpy, Pillow, and PySerial in binary form from: http://www.lfd.uci.edu/~gohlke/pythonlibs/

Download the latest version of PyUSB from: http://sourceforge.net/projects/pyusb/files/. Then, unzip the file. Finally, from the command line, run:
```     c:\python27\python.exe setup.py install```

Download and install libusb-win32 from: http://sourceforge.net/projects/libusb-win32/files/

Install STM32 VCP Driver: http://www.st.com/web/en/catalog/tools/PF257938
