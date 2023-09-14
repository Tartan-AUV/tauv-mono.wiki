# Summary
The submarine is treated as a rigid body with well-defined kinematic and dynamic equations modeling its motion. Let's go over some of these equations which are used frequently in the state estimation filters and controllers.

# Kinematics
The kinematics of a rigid body deal mostly with linear and angular position, velocity, and acceleration and how changes in each propagate throughout time. Some simplifying assumptions are made in order to make the equations reasonable. More information about this topic can be found in Fossen chapter 2.

### Position and Orientation
We describe the position $`\eta = [x, y, z]^T`$ of the vehicle in a NED (North, East, Down) right-handed coordinate frame. We describe the orientation $`\Theta = [\phi, \theta, \psi]^T`$ corresponding to roll, pitch, and yaw of the vehicle respectively using ZYX Euler angles. This rotation sequence corresponds first to a rotation about the z-axis, then a rotation about the intermediate y-axis, then a rotation about the x-axis.

Note that these quantities are written in the world-frame. The rotation matrix $` R_b^w(\Theta) `$ describes the rotation from a body-frame vector to the world frame parameterized by the body's orientation. 

```math
\begin{align*}
R_w^b(\Theta) &= R^T_{x, \phi} R^T_{y, \theta} R^T_{z, \psi} \\
R_b^w(\Theta) &= R_w^b(\Theta)^{-1} = R_w^b(\Theta)^T = R_{z, \psi} R_{y, \theta} R_{x, \phi}
\end{align*}
```

Where the $R$ matrices are rotation matrices about the specified axis by the specified amount. The order of these rotations makes sense, since to convert a vector from world to body frame, it goes through the aforementioned rotation sequence. As for the transposes, think about the vector $` [1, 0, 0] `$ represented in a body-frame which is rotated $\frac{\pi}{4}$ about the world-frame z-axis. In the body-frame, this vector is rotated $-\frac{\pi}{4}$ about the body-frame z-axis and is represented as such. 

For the vehicle kinematics, we're primarily concerned with the rotation from body to world. 

### Linear and Angular Velocity and Acceleration
The linear velocity $` v = [u,v,w]^T `$ and acceleration $` \dot{v} \in [\dot{u},\dot{v},\dot{w}]^T `$ are written in the NED body frame. Note that $` \dot{\eta} = R_b^w(\Theta) v `$ and similarly for $` \ddot{\eta} = R_b^w(\Theta)\dot{v} `$. Angular velocity $` \omega =[p,q,r]^T `$ and acceleration $` \alpha = [\dot{p},\dot{q},\dot{r}]^T `$ are written the NED body frame in axis-angle form (the vector direction describes the rotation direction and magnitude describes the rotation rate about the axis).

## 1-Step Prediction Equations
For 1-step predictions like in a state estimation Kalman Filter, it is acceptable to use the constant-acceleration Euler-integrated kinematic equations over the small prediction time-step. For longer prediction horizons, integration methods like [RK4](https://lpsa.swarthmore.edu/NumInt/NumIntFourth.html) are used. 

```math
\begin{bmatrix}
x_{t+1} \\ y_{t+1} \\ z_{t+1}
\end{bmatrix}
=
\begin{bmatrix}
x_{t} \\ y_{t} \\ z_{t}
\end{bmatrix}
+
\Delta t
\left(
R_b^w(\Theta)
\begin{bmatrix}
u_t \\ v_t \\ w_t
\end{bmatrix}
\right)
+
\frac{(\Delta t) ^2}{2}
\left(
R_b^w(\Theta)
\begin{bmatrix}
\dot{u}_t \\ \dot{v}_t \\ \dot{w}_t
\end{bmatrix}
\right)
```

This should remind you of the kinematic equation $` x_{t+1} = x_t + v\Delta t + \frac12 a (\Delta t)^2 `$, but now in 3D and with some rotation matrices to get everything in the correct frame. We define another transformation matrix $` T(\theta) `$:

```math
T(\Theta) = 
\begin{bmatrix}
1 & \sin(\phi) \tan(\theta) & \cos(\phi) \tan(\theta) \\
0 & \cos(\phi) & -\sin(\phi) \\
0 & \frac{\sin(\phi)}{\cos(\theta)} & \frac{\cos(\phi)}{\cos(\theta)}
\end{bmatrix}
```

Which maps body-frame axis-angle angular velocity into Euler angle rates. Note that this is **not** the same as the rotation matrix $R_b^w(\Theta)$. The body-frame angular velocity measures how quickly the body is rotating about its instantaneous body-frame axes. The Euler angle rates, on the other hand, measure the rate of change of roll, pitch, and yaw, which are usually not body-frame aligned (unless rotating about one axis -- think about this).  This matrix $T(\Theta)$ does more than just rotate the angular velocity into the world frame: it relates two different concepts of angular motion. 

With this, we can write:

```math
\begin{bmatrix}
\phi_{t+1} \\ \theta_{t+1} \\ \psi_{t+1}
\end{bmatrix}
=
\begin{bmatrix}
\phi_{t} \\ \theta_{t} \\ \psi_{t}
\end{bmatrix}
+
\Delta t
\left(
T(\Theta)
\begin{bmatrix}
p \\ q \\ r
\end{bmatrix}
\right)
```

The derivation for this $T(\Theta)$ matrix is given in Fossen 2.27. It is also common to leave out the second-order term of the 1-step angular coordinate prediction, i.e. not including $\ddot{\Theta}$ or $\alpha$. 

For the linear velocity, no rotations or transformations are needed:
```math
\begin{bmatrix}
u_{t+1} \\ v_{t+1} \\ w_{t+1}
\end{bmatrix}
=
\begin{bmatrix}
u_{t} \\ v_{t} \\ w_{t}
\end{bmatrix}
+
\Delta t
\begin{bmatrix}
\dot{u}_t \\ \dot{v}_t \\ \dot{w}_t
\end{bmatrix}
```

Since the velocities and accelerations are expressed in body frame, technically the velocity at time $t+1$ is in a different frame from the velocity and acceleration at time $t$, so a rotation should be needed to transform between the old and new body frames. In practice, this isn't done, because, over a sufficiently small prediction horizon / $\Delta t$, $R_b^{b\prime} \approx I$ where $b, b'$ are the old and new body frames.

Finally, we assume constant angular velocity and linear acceleration, i.e. $\omega_{t+1} = \omega_t$. This is obviously not actually true, but the state estimation filters correct this as we measure new angular velocity and linear acceleration. 

# Dynamics
The dynamics of a rigid body relate forces/torques and accelerations, i.e. **how much force is required to accelerate the body by some amount**. Note that the dynamics are usually written in the body-frame. More information about this topic can be found in Fossen chapters 3-7.

The simplest dynamics are for those of a point mass moving in 1D: $F = ma$ which defines this type relationship. The next level up are the dynamics for rigid bodies in 3D, which involve many parameters describing the mass distribution and other properties of the body. In our case, since the rigid body is underwater, we have other forces to consider, namely hydrostatic and hydrodynamic forces and moments.

## Rigid Body Dynamics
The rigid body dynamics are typically presented as the vector equation:
```math
M \dot{v} + C(v) v = \tau
```

where $M$ is the mass matrix, $C(v)$ is the Coriolis matrix, and $\tau$ is the vector of forces and torques applied to the body. For a full derivation of this, see Fossen chapter 3. Roughly, $M$ describes the mass and inertia of the body, so $M\dot{v}$ can be thought of a 3D version of the $ma$ part of Newton's second law coupled with $\tau = I\alpha$ where $\tau$ is torque and $I$ is inertia. 

The Coriolis matrix is a bit trickier and hard to physically intuit. It accounts for the interactions of linear and rotational motion and the fictitious forces present in rotating reference frames. See [Wikipedia](https://en.wikipedia.org/wiki/Coriolis_force#Intuitive_explanation) for more explanation. 

## AUV Rigid Body Dynamics
For submersed AUVs, the RBD equations are presented as:
```math
(M_{RB} + M_A)\dot{v} + (C_{RB}(v) + C_A(v))v + (D + D_n(v))v + g(\eta) = \tau
```

where:
- $M_{RB}$ and $M_A$ are the added mass and rigid body mass matrices
- $C_{RB}$ and $C_A$ are the added mass and rigid body Coriolis matrices
- $D$ and $D_n(v)$ are the linear and nonlinear damping matrices
- $g(v)$ is the gravity and buoyancy vector
- $\tau$ is the vector of forces and torques in the body-frame

The full form of these matrices can be found in Fossen chapter 7. With no assumptions about the shape or mass properties of the AUV, these matrices contain 100+ parameters. Luckily, we can make some simplifying assumptions which make finding the rigid body dynamics parameters tractable. 

For example, some simplifications we often make are:
- The vehicle has geometric symmetry about some of its axes
- Only consider linear and quadratic damping and assume low vehicle speed (neglect off-diagonal terms)

There are ways to get properties (mass, inertia, volume, center of gravity, center of buoyancy) out of the robot's CAD model. Other parameters must be tuned.

### Forward and Inverse Dynamics
The forward dynamics tell you what is the resulting acceleration when some force is applied to the body. The inverse dynamics tell you what force is required to get the body to accelerate by some amount. The dynamics as previously stated are the inverse dynamics equations, i.e. $f(\eta, v, \dot{v}) = \tau$, and the inverse dynamics are $f(\tau, \eta, v) = \dot{v}$. Both forms are useful for different things, like simulation and control. 