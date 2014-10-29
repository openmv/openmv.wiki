# Summary
The following modules are required for the PyQt4 IDE:
* ConfigParser
* PyQt4
* pySerial
* PyUSB

You also need:
* libusb for your platform

# Linux
(Tested on Linux Mint 13)

The following commands will install the above modules on Debian, Ubuntu, Mint, etc.:
```
$ sudo apt-get install python-2.7
$ sudo apt-get install python-qt4
$ sudo apt-get install python-pip
$ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 
$ sudo pip install pyserial
$ sudo pip install pyusb
```
if the pyusb install complains, try this:
```
$ sudo pip install --pre pyusb
```

# MacOS X
(tested on Mavericks)

Install homebrew with this command:
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
The script will explain what changes it will make and prompt you before the installation begins. 

Once you’ve installed Homebrew, insert the Homebrew directory at the beginning of your PATH environment variable. You can do this by adding the following line at the bottom of your ~/.profile file:

```export PATH=/usr/local/bin:/usr/local/sbin:$PATH```

(Instructions excerpted from [this guide](http://docs.python-guide.org/en/latest/starting/install/osx/))

Next, install Python, modules, and libraries:
```
% brew install python
% brew install pyqt
% pip install pyserial
% pip install --pre pyusb
```

# Windows
(not fully tested yet)

Install the latest Python 2.7: https://www.python.org/downloads/.

Install PyQt4 binary packages from: http://www.riverbankcomputing.com/software/pyqt/download
Scroll down and select the appropriate Python version and the 32- or 64-bit installer as appropriate.

Install pySerial in binary form from: http://www.lfd.uci.edu/~gohlke/pythonlibs/

Download the latest version of PyUSB from: http://sourceforge.net/projects/pyusb/files/. Then, unzip the file. Finally, from the command line, run:
```     c:\python27\python.exe setup.py install```

Download and install libusb-win32 from: http://sourceforge.net/projects/libusb-win32/files/

Install STM32 VCP Driver: http://www.st.com/web/en/catalog/tools/PF257938
