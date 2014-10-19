### How many FPS can it process ?
This depends on so many factors, the algorithm running, frame size, number of objects etc... For example, it can process ~25-30 FPS for blob detection and ~15FPS for face detection working with a QCIF frame.

### How come the FPS is lower when running the IDE ?
When the IDE is running, the frame buffer has to be locked (which slows things down) to make sure the IDE doesn't read the frame buffer while it's being written, and ends up with corrupted frames. So whatever FPS you see in the IDE it's probably much lower than the actual FPS.

### Does MicroPython slow things down ?
MicroPython is pretty fast, but other than that, it's only used to script the camera - call image processing and other functions- which are all implemented in C. There's an overhead to calling Python functions, of course, but it's insignificant.

### Is it possible to connect a battery for RTC ?
Yes, there's the 2-pin 2mm header on the top left, cut the solder bridge first, and then connect the battery , check the datasheet for voltage, to undo just solder back the bridge.