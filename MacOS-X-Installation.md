# MacOS X - Under construction
Note: tested on Mac OS X Mavericks (10.9)

## Using System Python

Rather than installing Python, use the version bundled with MacOS X.

## Install Homebrew

Run this in a terminal prompt and follow the instructions:

     ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

## Install dependencies

     $ sudo pip install numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer

     $ brew install pygtk

Add this to your .bash_profile:

     export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

## Next: Examples

Next you'll probably want to try running the script [[Examples]].