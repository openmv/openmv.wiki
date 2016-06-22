_Note: The following instructions are for running the IDE from scratch. There's a binary package included with the latest [release](https://github.com/iabdalkader/openmv/releases/latest), see [[Getting Started]] for more information._

## Installing dependencies
* Download and install Python-2.7 (Note: Check "Add Python.exe to Path")   
    [https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi](https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi)  

* Download the get-pip.py script  
    [https://bootstrap.pypa.io/get-pip.py](https://bootstrap.pypa.io/get-pip.py)

* Run the following commands   
    ```C:\>python get-pip.py```  
    ```C:\>python Python27/Tools/scripts/win_add2path.py```

    *You may also find this [guide](http://docs.python-guide.org/en/latest/starting/install/win/) useful for installing Python and PIP*

* Download and install the Microsoft Visual C++ Compiler   
[http://aka.ms/vcpython27](http://aka.ms/vcpython27)

* Install Python modules using PIP   
    ```C:\> python -m pip install numpy pyserial==2.7 Pillow```

* Install PyGTK using the all-in-one installer (Note: Check "PyGtkSourceView 2.2")   
    [http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.24/pygtk-all-in-one-2.24.2.win32-py2.7.msi](http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.24/pygtk-all-in-one-2.24.2.win32-py2.7.msi)   

## Installing drivers
#### Installing the VCP Driver   
* Follow the Micro Python board setup guide [[http://micropython.org/static/doc/Micro-Python-Windows-setup.pdf Micro-Python-Windows-setup.pdf]] which basically says to open the device manager, find the "Pyboard Virtual Comm Port" device, right click and update the comm port driver, select to browse your computer, and tell Windows to look on the actual mass storage device for the OpenMV Cam (there's a .inf file that is used). 

#### Windows 8 Driver Signature Enforcement
If you get the error message “The third party INF does not contain digital signature information.” when installing the INF file follow these steps:
* Click the “Power” button, press the <Shift> key and click restart at the same time.
* You will get a screen that says “Choose an option.”  Select “Troubleshoot.”
* In the “Troubleshoot” screen, select “Advanced Options.”
* In the “Advanced Options” screen, select “Startup Settings.”
* In the “Startup Settings” screen, click the “Restart” button.
* After the PC restarts, select item (7) Disable driver signature enforcement.”
You should now be able to install the INF file successfully.

## Running the IDE   
See [[Getting Started]] for more information on running the IDE and connecting to OpenMV.