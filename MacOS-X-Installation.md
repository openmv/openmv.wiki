# MacOS X - Under construction
Note: tested on Mac OS X Mavericks (10.9)

## Homebrew

Install python with homebrew: [[http://docs.python-guide.org/en/latest/starting/install/osx/]]

## Virtualenv

TBD.

## Install dependencies

     $ sudo pip install --allow-all-external --allow-unverified PyGTKCodeBuffer numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer

     $ brew install pygtk

Add this to your .bash_profile:

     export PYTHONPATH=/usr/local/lib/python2.7/site-packages:$PYTHONPATH

### MacPorts

MacPorts instructions: [[https://www.macports.org/install.php installation]]

[[Install Python with MacPorts|http://truongtx.me/2014/02/25/mac-os-install-python-pip-virtualenv-using-macports/]]

### Install pygtk

     % port uninstall -fb gobject-introspection py27-gobject
     % sudo port install gobject-introspection
     % sudo port install py27-gobject
[[http://macpkg.sourceforge.net/]]

     % sudo port install gtk2
     % sudo port install py27-pygtk

Error: Failed to install gtk2
Please see the log file for port gtk2 for details:
    /opt/local/var/macports/logs/_opt_local_var_macports_sources_rsync.macports.org_release_tarballs_ports_gnome_gtk2/gtk2/main.log
Error: The following dependencies were not installed: gtk2 libglade2 py27-cairo py27-gobject py27-numpy fftw-3 py27-cython cython_select py27-nose nosetests_select
To report a bug, follow the instructions in the guide:
    http://guide.macports.org/#project.tickets

TBD.

## Next: Examples

Next you'll probably want to try running the script [[Examples]].