To create a new udev rule:  
`cd  /etc/udev/rules.d/`

Create a new file as sudo:  
`sudo gedit 56-orbbec.rules`

Copy paste the following lines:  
`SUBSYSTEM=="usb", ATTR{idProduct}=="0400", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0401", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0402", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0403", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0404", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0405", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0406", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0407", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0408", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="0409", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"
SUBSYSTEM=="usb", ATTR{idProduct}=="040a", ATTR{idVendor}=="2bc5", MODE:="0666", OWNER:="root", GROUP:="video"`

Restart the udev system service:  
`sudo service udev reload`  
`sudo service udev restart`

Then unplug and replug the camera in.

To run the camera (make sure you have `roscore` running):  
`roslaunch astra_launch astra.launch`  

Next, open rviz and change the "Fixed Frame" component under "Displays" to "camera_link"

## Recording and Running a Rosbag with Point Cloud  
First, make sure you have the camera running in rviz (see previous steps).  
Next, to record a rosbag, run the following command, replacing `NAME` with the desired name for the rosbag file. This will save the file to wherever you are running the command.  
`rosbag record -O NAME /tf /camera/depth_registered/points`  
To run the rosbag, execute the following command:  
`rosbag play point_cloud_tf3.bag --loop`  
You will see the playback running in rviz.

## Source:  
http://wiki.ros.org/astra_camera