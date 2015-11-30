# color recognition

## 1. Process image and control OP LED
This tutorial describes how to interface ROS and OpenCV by converting ROS images into OpenCV images and how to control OP LED. Included is a sample node that can be used as a template for your own node.

This package subscribes ROS image(sensor_msgs/Image) and calculates the RGB average value of center of image. And It controls the LED of ROBOTIS OP to same color. (It works with example_read_write of [robotis example package](https://github.com/ROBOTIS-GIT/ROBOTIS-OP/tree/master/robotis_example))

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
$ roslaunch color_recognition color_recognition_op.launch
```

##2. Nodes
###2.1 color_recognition_node
2.1.1 Subscribed Topics
* image_raw ([sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)) : The image topic. Should be remapped to the name of the real image topic.

2.1.2 Published Topics
* Image_out ([sensor_msgs/Image](http://docs.ros.org/api/sensor_msgs/html/msg/Image.html)) : Output image topic.

* head_led_color ([std_msgs/ColorRGBA](http://docs.ros.org/api/std_msgs/html/msg/ColorRGBA.html)) : ROBOTIS OP2 led control topic.

2.1.3 Parameters
* None