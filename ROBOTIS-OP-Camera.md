#ROBOTIS OP Camera
##1. Description
A collection of node(let)s that stream images from USB cameras (UVC) and provide CameraInfo messages to users. It was modified base on the [uvc_camera](http://wiki.ros.org/uvc_camera), because ROBOTIS OP's camera is assembled upside down.


###1.1 Installation
Get source code

```
$ cd %YOUR_CATKIN_WORKSPACE_HOME%/src

$ git clone https://github.com/KaymanJung/ROBOTIS-OP.git
```
Build package
```
$ cd %YOUR_CATKIN_WORKSPACE_HOME%/

$ catkin_make
```

###1.2 Running the package
```
$ roslaunch robotis_op_camera robotis_op_camera.launch
```

##2. Nodes
###2.1 camera_node / CameraNodelet
UVC/USB camera driver.

2.1.1 Subscribed Topics
* **None**

2.1.2 Published Topics
* **image_raw ([sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html))** : A stream of images from the camera. 

* **camera_info ([sensor_msgs/CameraInfo](http://docs.ros.org/api/sensor_msgs/html/msg/CameraInfo.html))** : Camera intrinsics for images published on camera/image_raw with matching time stamps and frame IDs. If CameraInfo calibration is not available or is incompatible with the current video_mode, uncalibrated data will be provided instead. 

2.1.3 Services
* **set_camera_info ([sensor_msgs/SetCameraInfo](http://docs.ros.org/api/sensor_msgs/html/srv/SetCameraInfo.html))** : Set the camera's calibration. 

2.1.4 Parameters
* camera_info_url (string, default: ) : URL to camera's calibration file. See camera_info_manager. 

* device (string, default: /dev/video0) : Path to camera's device file 

* fps (int, default: 10) : Frames per second to request from camera 

* width (int, default: 640) : Width of image to request from camera 

* height (int, default: 480) : Height of image to request from camera 

* frame_id (string, default: frame) : TF frame representing position, orientation of camera 

* other parameters are described in [example.launch](https://github.com/KaymanJung/ROBOTIS-OP/blob/master/robotis_op_camera/launch/example.launch).