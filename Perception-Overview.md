# Physical Equipment:
### [OAKD Cameras](https://docs.luxonis.com/projects/api/en/latest/)
* Currently used for capturing images and depth processing
### [Ping 360 Sonar](https://bluerobotics.com/store/sensors-sonars-cameras/sonar/ping360-sonar-r1-rp/)
* Currently out of use due to poor signal processing scripting plus possible physical limitations

# Vision
The OAKD's themselves have a left and right monochrome (grayscale) camera, and a center rgb (color) camera. 
Depth processing works onboard with the OAKDs themselves comparing the left and right images, using image disparity and triangulation to figure out how far objects in their field of view are.
* This is all abstracted away by the onboard OAKD processing.  
* Results stored and published to a [depth map](https://docs.luxonis.com/projects/api/en/latest/components/nodes/stereo_depth/)
 
# [ROS](http://wiki.ros.org/Nodes) integration
ROS is used for both inter and intra system communication. Computation is done by individual "nodes" in our system in the same way that object-oriented class abstracts away computation from other classes but while also allowing different parts of the system to interact asynchronously. 
* Nodes do computation independently of each other, and send and receive messages on their own time, which is something regular classes would not be able to do (we cannot have multiple classes executing simultaneously without ROS)
## Nodes
* [Camera node](https://github.com/Tartan-AUV/TAUV-ROS-Packages/blob/develop/src/packages/tauv_vehicle/src/cameras/oakd_ros.py) publishes the the frame-by-frame RGB image and [depth map](https://docs.luxonis.com/projects/api/en/latest/components/nodes/stereo_depth/) (image where every pixel represents the distance from the camera to whatever object is at that pixel in meters)
* Color image topic: "/oakd/oakd_front/color_image"
* Depth map topic: "/oakd/oakd_front/depth_map"

# Detectors
“Detectors” subscribe to image topics, process the images and output detections.
* [Darknet](https://pjreddie.com/darknet/yolo/), which uses the YOLOv3 object detection algorithm to do object classification.
    * Publishes [bounding boxes](https://github.com/leggedrobotics/darknet_ros/blob/master/darknet_ros_msgs/msg/BoundingBox.msg)
* Gate detector (TODO)
* Shape detector (TODO)

# Transforms
[Transform node] (https://github.com/Tartan-AUV/TAUV-ROS-Packages/blob/develop/src/packages/tauv_common/src/vision/detectors/transform_detections.py) changes the frame of the detections from camera to world frame. 
* These frame transforms convert the position of objects as seen from the perspective of the camera to the navigational frame of the submarine. Object positions will be initially known relative to the sensor that detected them. However, if we want the submarine positioning system to understand what that means, we need to communicate the detection position relative to some common origin as, for example, the positioning system, which we use to navigate. Thus frame transforms account for this math to calculate, given our knowledge of the camera’s location and submarine’s location, where the object we detected is really, relative to the world as the submarine's navigation sees it. The transform node does this calculation for all detections, and publishes the object positions relative to “world frame”.

# [Bucket System](https://github.com/Tartan-AUV/TAUV-ROS-Packages/tree/develop/src/packages/tauv_common/src/vision/detector_bucket_cpp)
The bucket system is a software filtering system for detections in world frame. 
* Vision and robotics in general is very noisy, and there’s a lot of error. Individual detections don’t give us great estimates for object positions.
* Taking a bunch of different detection measurements and combining them gives a much better estimate for where this object really is. 
The bucket system also has the job of remembering where the different detections occurred during our run, creating object permanence.
* Even if we aren’t actively seeing a detection, we have its position in memory if we have previously detected it. 
* Last layer of the system

### [Kalman filtering](http://www.cs.unc.edu/~tracker/media/pdf/SIGGRAPH2001_CoursePack_08.pdf)
* The mathematical technique used to combine the position estimates