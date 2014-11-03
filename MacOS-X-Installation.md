# MacOS X - Under construction
Note: tested on Mac OS X Mavericks (10.9)

## Using System Python

Rather than installing Python, use the version bundled with MacOS X.

## Install Homebrew

Run this in a terminal prompt and follow the instructions:

     ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Install dependencies

     $ sudo pip install numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer

     $ brew install pygtk libusb

Add this to your ```~/.bash_profile``` so Python can find the Python modules you installed with Homebrew:

     export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

## Serial Port

To find the serial port used by your OpenMV Cam, unplug all USB serial devices, plug in your OpenMV cam, and issue the following command:

     $ ls /dev/tty.usbmodem*

You should see something like the following, which is the serial device for your OpenMV Cam.

     /dev/tty.usbmodem1422

Next, create a ```openmv.config``` file in the ```openmv/usr``` directory that contains the following. Be sure to set serial_port to the device you found with the serial port device you found with ```ls``` above:

     [main]
     board = openmv1
     serial_port = /dev/tty.usbmodem1422
     recent =

Now launch the IDE by typing ```./openmv-ide.py``` from the ```openmv/usr``` directory.

## Next: Examples

Next you'll probably want to try running the script [[Examples]].