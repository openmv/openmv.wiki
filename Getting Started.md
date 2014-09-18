You'll need to install a variety of software before you can get started with OpenMV Cam.

# Linux Debian, Ubuntu, Mint
Note: Tested on Mint 13

## Install libusb

     $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 

## Install PyUSB

     $ sudo apt-get install python-pip
     $ sudo pip install pyusb

If you are getting the following error:

       Could not find a version that satisfies the requirement pyusb (from versions: 1.0.0a2, 1.0.0a2, 1.0.0a3, 1.0.0a3, 1.0.0b1)

Then use the --pre flag instead.. It tells pip to accept pre-release (alpha, beta) versions.

     $ sudo pip install --pre pyusb

# Install other requried Python software

     $ sudo apt-get install python-numpy
     $ sudo pip install pySerial
     $ sudo apt-get install python-gtksourceview2

# and then...

What do you get when you cross between an elephant and a rhino?