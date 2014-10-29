= Summary =
The following modules are required for the PyQt4 IDE

* ConfigParser (configparser for Python3)
* PyQt4
* pySerial
* PyUSB
* numpy

You also need:

libusb for your platform

= Linux =

The following commands will install the above modules on Debian, Ubuntu, Mint, etc.:

   $ sudo apt-get install python-2.7 pip python-qt4 python-pip python-numpy python-serial
   $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 
   $ sudo pip install pyusb
   or
   $ sudo pip install --pre pyusb

= MacOS X =

MacOSX
======
(tested on Mavericks)

Install homebrew and Python: 
[http://docs.python-guide.org/en/latest/starting/install/osx/]

% brew install python
% brew install pyqt
% pip install pyserial
% pip install --pre pyusb
% pip install numpy
