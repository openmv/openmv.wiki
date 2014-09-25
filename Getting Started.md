# Quick Start

Plug in the camera into your computer's USB. If everything is ok, you should see the LED blinking a blue heartbeat.  If you don't see that, contact us on the openmvcam Google group.

# Getting the openmv Software

     $ git clone --recursive https://github.com/iabdalkader/openmv.git

If you already cloned the repo without the --recursive flag, then do this:

     $ rm -rf src/micropython
     $ git submodule update --init --recursive

When attempting the above, if you are getting this error:

     Permission denied (publickey).
     fatal: The remote end hung up unexpectedly

try [[generating SSH keys and associating with your GitHub account|https://help.github.com/articles/generating-ssh-keys]]

# Getting Ready to Write Scripts

You'll need to install a variety of software before you can get started with OpenMV Cam IDE.

## Linux Debian, Ubuntu, Mint
Note: Tested on Mint 13

### Install libusb

     $ sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev 

### Install Python PIP

     $ sudo apt-get install python-pip

### Install PyUSB

     $ sudo pip install pyusb

If you are getting the following error:

       Could not find a version that satisfies the requirement pyusb (from versions: 1.0.0a2, 1.0.0a2, 1.0.0a3, 1.0.0a3, 1.0.0b1)

Then use the --pre flag instead.. It tells pip to accept pre-release (alpha, beta) versions.

     $ sudo pip install --pre pyusb

### Install numpy

     $ sudo apt-get install python-numpy

### Install pySerial

     $ sudo apt-get install python-serial

### Install gtksourceview2

     $ sudo apt-get install python-gtksourceview2

### Install dfu-util

Download the source gzip tarball, version 0.8 or higher, from [dfu-util.gnumonks.org](http://dfu-util.gnumonks.org/) then

     $ wget http://dfu-util.gnumonks.org/releases/dfu-util-0.8.tar.gz
     $ tar zxvf dfu-util-0.8.tar.gz
     $ cd dfu-util-0.8
     $ ./configure
     $ make
     $ sudo make install

### Install udev rules

To set permissions when the OpenMV Cam is plugged in, you'll have to install the udev rules file found in the ```udev``` subdirectory of the openmv directory.

     $ cd udev
     $ sudo cp 50-openmv.rules /etc/udev/rules.d/
     $ sudo udevadm control --reload-rules

The changes won't take effect until you've unplugged the OpenMV Cam from USB and plugged it back in again.

## Windows

TBD.

     $ sudo pip install pySerial

## MacOS X - Under construction
Note: tested on Mac OS X Mavericks (10.9)

### Install MacPorts or homebrew

[[https://www.macports.org/install.php installation]]

[[http://brew.sh/ instructions]

[[Install Python with MacPorts|http://truongtx.me/2014/02/25/mac-os-install-python-pip-virtualenv-using-macports/]]
### Install pygtk

     % port uninstall -fb gobject-introspection py27-gobject
     % sudo port install gobject-introspection
     % sudo port install py27-gobject
[[http://macpkg.sourceforge.net/]]

     % sudo port install gtk2
     % sudo port install py27-pygtk
     % sudo port install vte

Error: Failed to install gtk2
Please see the log file for port gtk2 for details:
    /opt/local/var/macports/logs/_opt_local_var_macports_sources_rsync.macports.org_release_tarballs_ports_gnome_gtk2/gtk2/main.log
Error: The following dependencies were not installed: gtk2 libglade2 py27-cairo py27-gobject py27-numpy fftw-3 py27-cython cython_select py27-nose nosetests_select
To report a bug, follow the instructions in the guide:
    http://guide.macports.org/#project.tickets

TBD.