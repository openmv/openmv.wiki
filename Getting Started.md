# Quick Start

Plug in the camera into your computer's USB. If everything is ok, you should see the LED blinking a blue heartbeat.  If you don't see that, contact us on the openmvcam Google group.

## Getting the openmv Software

The latest stable release can be found here:

`https://github.com/iabdalkader/openmv/releases`

For development, clone the repository:

     $ git clone --recursive https://github.com/iabdalkader/openmv.git

If you already cloned the repo without the --recursive flag, then do this:

     $ rm -rf src/micropython
     $ git submodule update --init --recursive

When attempting the above, if you are getting this error:

     Permission denied (publickey).
     fatal: The remote end hung up unexpectedly

try [[generating SSH keys and associating with your GitHub            account|https://help.github.com/articles/generating-ssh-keys]]

## Installing Additional Software

You'll need to install a variety of software before you can get started with OpenMV Cam IDE.

## PyQt4-based IDE:
* [[PyQt4 IDE Installation]] (Windows, Mac, Linux)

## GTK-based IDE:
* [[Linux Installation]]
* [[Windows Installation]]
* [[MacOS X Installation]]

## Next: Examples

Next you'll probably want to try running the script [[Examples]].