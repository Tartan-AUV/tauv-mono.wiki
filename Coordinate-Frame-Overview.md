# Coordinate Frames
When representing the position and orientation of a rigid body in space, we need to establish a common frame of reference in which coordinates and orientations are written. Combining and transforming between different coordinate frames allows us to define positions in convenient ways and represent the robot pose correctly.

For Kingfisher, we define an unmoving spatial or world frame as well as a robot frame and sensor frames within which positions are reported. We can represent positions and orientations with matrices and can use matrix transformations to convert between two different coordinate frames. For more information on the mathematics behind frames and transforms, see ["Configuration Space"](http://hades.mech.northwestern.edu/images/7/7f/MR.pdf) and ["Rigid-Body Motions"](http://hades.mech.northwestern.edu/images/7/7f/MR.pdf) in Modern Robotics (Lynch).

Specifically, our coordinate frame tree looks like this:

<img width="400" alt="frames" src="https://user-images.githubusercontent.com/8687283/217059896-af041d34-ef12-4610-985c-f0b369d0709a.png">

# Introduction
The world frame is the unmoving frame which we fix somewhere in space (like in the corner of the pool or edge of the water tank, for example) for the duration of a water test or run. Consider the following example, where coordinates are written in terms of $(x, y, \theta)$:


We set the origin of the world frame to be the bottom left corner of the pool, $(0,0,0^{\circ} )$. We then throw the submarine in the water and start state estimation at $(12, 0, 0^{\circ})_{W}$. The transform which describes the origin of the `odom` frame is written as `world->odom = (12, 0, 0)` We drive the sub around to the position $(20, 20, 45^{\circ})_W$. The transform which describes where the submarine is w.r.t `odom` is written as `odom->vehicle = (8, 20, 45)`. The transform which describes where the submarine is w.r.t `world` is written as `world->vehicle = (20, 20, 45)`. Note that we do **not** directly measure `world->vehicle`, and we instead only get `odom->vehicle` from state estimation. Since we know `world->odom`, we can get `world->vehicle` by 

<img width="330" alt="Screen Shot 2023-02-07 at 6 23 45 PM" src="https://user-images.githubusercontent.com/8687283/217389574-218a66e9-23bb-429d-945d-13a8cf0cdfdf.png">

### `world` frame
### `odom` frame
### `vehicle` frame
### `mission` frame
### `sensor` frames