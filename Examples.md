OpenMV Cam software ships with some examples. Here are ones you can try out in the openmv-ide.py client IDE. 

# Running an Example
If you haven't yet, click the connect icon to connect the IDE to the camera module.

For each script, click File>Open and open the corresponding python script. 

The script can then be downloaded to and run by micropython on the OpenMV Cam board by clicking the gear icon in the toolbar. You can halt the board by clicking the cancel icon (red circle/slash).

# fb_viewer.py

This script simply grabs video frames from the camera and displays them in the IDE.

# blob_detect.py

This script looks for red, green, or blue objects and draws white, bounding boxes around each detected blob of color.

# write_jpeg.py

This script captures a JPEG image from the camera and writes it to the microSD card.

# face_detection.py

This script uses an OpenCV cascade to detect faces.

Before you can run the example, convert a Haar cascade in OpenCV format into OpenMV Cam format. The cascade you want is in ```openmv/usr/data/haar/haarcascade_frontalface_default.xml```. We find using 13 cascades is a reasonable place to start.
     
     $ ./openmv-cascade.py data/haar/haarcascade_frontalface_default.xml 13

Next, insert a microSD card into the OpenMV Cam and press reset. Once the drive mounts, move the cascade file ```haarcascade_frontalface_default.cascade``` to the microSD card mass storage device and rename it to ```frontalface.cascade```.

Now launch the openmv-ide.py and under File>Examples, load face_detection.py. Connect to the camera and run the script. You should see a grascale image and with proper lighting, a box will be drawn around faces. You may see some false detects flashing by once in awhile but on a real face, the box should surround the face on most frames.

# face_tracking.py

TBD

# template_matching.py

TBD

# keypoints.py

TBD