_Note: There's a standalone package attached to the latest [release](https://github.com/iabdalkader/openmv/releases/latest), tested on Windows 7 32/64-bit, Windows 8 64-bit. Use DfuSe to update the firmware image included with the installer located in `C:\ProgramFiles\OpenMV\firmware\openmv.dfu`, the following instructions are for installing from scratch._

## Installing dependencies
* Download and install Python-2.7 (*Make sure you check "Add Python.exe to Path"*)    
    [https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi](https://www.python.org/ftp/python/2.7.8/python-2.7.8.msi)   

* Download the get-pip.py script  
    [https://raw.github.com/pypa/pip/master/contrib/get-pip.py](https://raw.github.com/pypa/pip/master/contrib/get-pip.py)

* Run the following commands   
    ```C:\>python get-pip.py```  
    ```C:\>python Python27/Tools/scripts/win_add2path.py```

    *You may also find this [guide](http://docs.python-guide.org/en/latest/starting/install/win/) useful for installing Python and PIP*

* Download and install the Microsoft Visual C++ Compiler   
[http://aka.ms/vcpython27](http://aka.ms/vcpython27)

* Install Python modules using PIP   
    ```C:\> python -m pip install numpy pyserial==2.7 Pillow```

* Install PyGTK using the all-in-one installer   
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
* Download the latest OpenMV software release   
    [https://github.com/iabdalkader/openmv/releases/latest](https://github.com/iabdalkader/openmv/releases/latest)

* Right click the ```openmv-ide.py``` file in ```openmv\usr\``` and select ```Open with...``` and then select Python and check the box that tells Windows to always use Python to open this file type. After that you can double-click the ```openmv-ide.py``` file.    

    *You can also run from the command shell (cmd.exe).  Just run ```python openmv-ide.py```*

* Select the correct COM port using the preferences dialog and press the connect button.   

## Next: Examples   
Next you'll probably want to try running the script [[Examples]].
*Tested on Windows 7*