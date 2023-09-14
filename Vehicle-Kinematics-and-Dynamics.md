# Summary
The submarine is treated as a rigid body with well-defined kinematic and dynamic equations modeling its motion. Let's go over some of these equations which are used heavily in the state estimation filters and controllers

# Kinematics
The kinematics of a rigid body deal mostly with linear and angular position, velocity, and acceleration and how changes in each propagate throughout time. Some simplifying assumptions are made in order to make the equations reasonable. More information about this topic can be found in Fossen chapter 2.

### Position and Orientation
We describe the position $`\eta = [x, y, z]^T`$ of the vehicle in a NED (North, East, Down) right-handed coordinate frame. We describe the orientation $`\Theta = [\phi, \theta, \psi]^T`$ corresponding to roll, pitch, and yaw of the vehicle respectively using ZYX Euler angles. This rotation sequence corresponds first to a rotation about the z-axis, then a rotation about the intermediate y-axis, then a rotation about the x-axis.

Note that these quantities are written in the world-frame. The rotation matrix $R_b^w(\Theta)$ describes the rotation from a body-frame vector to the world frame parameterized by the body's orientation. 

```math
R_w^b(\Theta) = R^T_{x, \phi} R^T_{y, \theta) R^T_{z, \psi}
```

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

The derivation for this $T(\Theta)$ matrix is given in Fossen 2.27.

It is also common to leave out the second-order term of the 1-step angular coordinate prediction, i.e. not including $\ddot{\Theta}$ or $\alpha$. 

TODO rest


# Dynamics