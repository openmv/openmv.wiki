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
    ```C:\> python -m pip install --allow-all-external --allow-unverified PyGTKCodeBuffer numpy pyserial pyusb==1.0.0b2 Pillow PyGTKCodeBuffer```

* Install PyGTK using the all-in-one installer   
    [http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.22/pygtk-all-in-one-2.22.6.win32-py2.7.msi](http://ftp.gnome.org/pub/GNOME/binaries/win32/pygtk/2.22/pygtk-all-in-one-2.22.6.win32-py2.7.msi)

* Install the VCP Driver   
    Follow the Micro Python board setup guide [[http://micropython.org/static/doc/Micro-Python-Windows-setup.pdf Micro-Python-Windows-setup.pdf]] which basically says to open the device manager, find the "Pyboard Virtual Comm Port" device, right click and update the comm port driver, select to browse your computer, and tell Windows to look on the actual mass storage device for the OpenMV Cam (there's a .inf file that is used).

* Install libusb backend using [zadig](http://zadig.akeo.ie/)   
Note: After this step, Windows default drivers will not be able to access the interface you choose here after, so choose the interface you're least likely to use (interface 0 is the Mass Storage Device, interface 1 is the CDC i.e com port), the IDE/libusb will have exclusive access to this interface. This is the best we can do with Windows right now.   
    ![](https://raw.githubusercontent.com/iabdalkader/openmv/master/imgs/zadig.png)   

## Running the IDE   
* Download the latest OpenMV software release   
    [https://github.com/iabdalkader/openmv/releases/latest](https://github.com/iabdalkader/openmv/releases/latest)

* Set the correct COM port in ```openmv/usr/openmv.config``` ex:   
    ```serial_port = COM1```

* Right click the ```openmv-ide.py``` file in ```openmv\usr\``` and select ```Open with...``` and then select Python and check the box that tells Windows to always use Python to open this file type. After that you can double-click the ```openmv-ide.py``` file.

    *You can also run from the command shell (cmd.exe).  Just run ```python openmv-ide.py```*

## Next: Examples

Next you'll probably want to try running the script [[Examples]].

*Tested on Windows 7*