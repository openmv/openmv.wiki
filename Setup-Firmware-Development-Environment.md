# Firmware Development Environment

Hi, thanks for being interested in installing the OpenMV Firmware Development Environment. This guide will cover how to install the development environment on Windows, Mac, and Linux.

## Windows Installation

Okay, I lied, there's no Windows development environment. Instead you can install Ubuntu on a virtual machine running on your windows machine:

1. You can get VMware Player for free [here](https://my.vmware.com/web/vmware/free#desktop_end_user_computing/vmware_workstation_player/12_0 to run Ubuntu). Or, you can get VirtualBox [here](https://www.virtualbox.org/wiki/Downloads). Both options are free, but, I've never used VirtualBox so I can't vouch for it. VMware player is great however.
2. Download Ubuntu [here](http://www.ubuntu.com/desktop). Then use whatever virtual machine software you installed to install the operating system. VMware Player makes this easy with a automated install option where it will install everything for you without you having to do anything other than enter your name and password initially.
3. Install any updates, etc. for your operating system. Also, if you're using VMware Player make sure to install VMware Tools so you can drag and drop files between your Windows desktop and Ubuntu desktop.

## Mac Installation

Okay, I lied, there's no Mac development environment. Instead you can install Ubuntu on a virtual machine running on your mac machine:

1. You can get VMware Fusion (paid) [here](https://www.vmware.com/products/fusion/) to run Ubuntu. Or, you can get VirtualBox [here](https://www.virtualbox.org/wiki/Downloads). VirtualBox is free, but, I've never used VirtualBox so I can't vouch for it. VMware Fusion is great however.
2. Download Ubuntu [here](http://www.ubuntu.com/desktop). Then use whatever virtual machine software you installed to install the operating system. VMware Fusion makes this easy with a automated install option where it will install everything for you without you having to do anything other than enter your name and password initially.
3. Install any updates, etc. for your operating system. Also, if you're using VMware Fusion make sure to install VMware Tools so you can drag and drop files between your Mac desktop and Ubuntu desktop.

## Linux Installation

Open a terminal and run the following commands:

    sudo apt-get install gcc-arm-non-eabi
    sudo apt-get install libc6-i386
    sudo apt-get install python2.7 python-dev python-pi
    sudo apt-get install libusb-1.0-0 libusb-1.0-0-dev
    sudo apt-get install python-gtksourceview2
    sudo pip install numpy pyserial==2.7 pyusb==1.0.0b2 Pillow
    sudo apt-get install git

This should install all the libraries and stuff on your computer. If you get an error Google for the solution. Anyway, next you need to install the OpenMV GitHub Repo. First, `cd` in your terminal to a place where you want to put the repo then:

    git clone --recursive https://github.com/openmv/openmv.git
    cd openmv/udev
    sudo cp 50-openmv.rules /etc/udev/rules.d/
    sudo udevadm control --reload-rules
    sudo adduser (username) dialout

Then log back out and log back in again. You should be ready to go now with the Firmware Development Environment.

## Qt Creator Installation