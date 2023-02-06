# Coordinate Frames
When representing the position and orientation of a rigid body in space, we need to establish a common frame of reference in which coordinates and orientations are written. Combining and transforming between different coordinate frames allows us to define positions in convenient ways and represent the robot pose correctly.

For Kingfisher, we define an unmoving spatial or world frame as well as a robot frame and sensor frames within which positions are reported. We can represent positions and orientations with matrices and can use matrix transformations to convert between two different coordinate frames. For more information on the mathematics behind frames and transforms, see ["Configuration Space"](http://hades.mech.northwestern.edu/images/7/7f/MR.pdf) and ["Rigid-Body Motions"](http://hades.mech.northwestern.edu/images/7/7f/MR.pdf) in Modern Robotics (Lynch).

Specifically, our coordinate frame tree looks like this:

<img width="428" alt="frames" src="https://user-images.githubusercontent.com/8687283/217059896-af041d34-ef12-4610-985c-f0b369d0709a.png">

### `world` frame
The world frame is the unmoving frame which we fix somewhere in space (like in the corner of the pool or edge of the water tank, for example) for the duration of a water test or run. Consider the following example:
> Ex

### `odom` frame
### `vehicle` frame
### `mission` frame
### `sensor` frames