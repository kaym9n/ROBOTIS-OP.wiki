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

##3. Code
###3.1 [color_recognition.h](https://github.com/KaymanJung/ROBOTIS-OP/blob/master/color_recognition/include/color_recognition/color_recognition.h)

```
//std
#include <string>

//ros dependencies
#include <ros/ros.h>
#include <image_transport/image_transport.h>
#include <cv_bridge/cv_bridge.h>
#include <std_msgs/ColorRGBA.h>
#include <sensor_msgs/image_encodings.h>

const unsigned int IMG_MONO = 0;
const unsigned int IMG_RGB8 = 1;

class ColorRecogNode
{
protected:

    //ros node handle
    ros::NodeHandle nh;

    //image publisher/subscriber
    image_transport::ImageTransport it;
    image_transport::Publisher imagePub;
    image_transport::Subscriber imageSubs;
    cv_bridge::CvImagePtr cvImgPtr;

    // led color publisher
    std_msgs::ColorRGBA colorMsg;
    ros::Publisher colorPub;

    //flag indicating a new image has been received
    bool newImageFlag;

    //img encoding id
    unsigned int imgEncoding;
    int recog_size;
    int image_height, image_width;
    int start_height, start_width;

protected:
    //callbacks to image subscription
    void imageCallback(const sensor_msgs::Image::ConstPtr &msg);

public:
    //constructor
    ColorRecogNode();

    //destructor
    ~ColorRecogNode();

    //checks if a new image has been received
    bool newImage();

    //execute circle detection with the cureent image
    void process();

    //publish the output image (input image + marked circles)
    void publishImage();

    //publish the circle set data
    void publishColor();
};
```

Let's break down the above header file.
```
#include <image_transport/image_transport.h>
#include <cv_bridge/cv_bridge.h>
```
Using [image_transport](wiki.ros.org/image_transport) for publishing and subscribing to images in ROS allows you to subscribe to compressed image streams. Remember to include image_transport in your package.xml. 

Includes the header for CvBridge as well as some useful constants and functions related to [image encodings](http://docs.ros.org/api/sensor_msgs/html/namespacesensor__msgs_1_1image__encodings.html). Remember to include cv_bridge in your package.xml. 

```
//image publisher/subscriber
image_transport::ImageTransport it;
image_transport::Publisher imagePub;
image_transport::Subscriber imageSubs;
cv_bridge::CvImagePtr cvImgPtr;

// led color publisher
std_msgs::ColorRGBA colorMsg;
ros::Publisher colorPub;
```
Subscribe to an image topic "in" and advertise an image topic "out" using [image_transport](wiki.ros.org/image_transport). And Publish topic to control led(colorPub).