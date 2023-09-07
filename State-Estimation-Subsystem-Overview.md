# Summary
The state estimation is responsible for tracking the state (position, orientation, velocity, etc.) of the vehicle based on the fusion of different sensor readings and knowledge of vehicle dynamics (more on that later). The vehicle is treated as a rigid body for state estimation and controls purposes.

# State Vector
The full state vector $\eta$ we wish to track throughout time consists of 18 components:

- World frame position and orientation: $[x, y, z, \phi, \theta, \psi]$
- Body frame linear and angular velocity: $[u, v, w, p, q, r]$
- Body frame linear and angular acceleration: $[\dot{u}, \dot{v}, \dot{w}, \dot{p}, \dot{q}, \dot{r}]$

The first three elements of each vector are linear coordinates and second three are angular coordinates. 

# Extended Kalman Filter
To fuse the readings of our localization sensors, we use a discrete-time Extended Kalman Filter (EKF). Please consult the reading library on Kalman Filtering and EKF techniques to become familiarized. The design matrices and kinematics for the EKF are outlined below for clarity. The evolution of the system is written as:

$$
\vec{\eta}_{t+1} = F_t \vec{\eta}_t + G_t \vec{u}_t
$$

where $\vec{\eta}$ is the state vector and $\vec{u}$ is the control vector.

## Design Matrix $F$
Let's establish a few matrices. $` R_{b}^{w}(\Theta_t) = R(\phi_{t}, \theta_{t}, \psi_{t})_b^w `$ is the rotation matrix that rotates vectors from the body frame to the world frame. $`T_\Theta(\Theta_t) = T(\phi_{t}, \theta_{t}, \psi_{t})_{b}^{w}`$ is the transformation matrix which maps axis-angle angular velocity to Euler angle rates.

Now let's examine the kinematics.

We get the new world-frame NED position by rotating the body-frame linear velocity and acceleration into the world-frame and applying the constant-acceleration kinematic equations over our estimation interval $\Delta t$ (_Note_: we assume constant acceleration over this interval because it's very short). 

```math
\begin{bmatrix}
x_{t+1} \\ y_{t+1} \\ z_{t+1}
\end{bmatrix} =
\begin{bmatrix}
x_{t} \\ y_{t} \\ z_{t}
\end{bmatrix}
+
\Delta t
\left(
R_{b}^{w}(\Theta_t)
\begin{bmatrix}
u_t \\ v_t \\ w_t
\end{bmatrix}
\right)
+
\frac{(\Delta t)^2}{2}
\left(
R_{b}^{w}(\Theta_t)
\begin{bmatrix}
\dot{u}_t \\ \dot{v}_t \\ \dot{w}_t
\end{bmatrix} 
\right)
```

For updating orientation, we have a similar-looking expression:

```math
\begin{bmatrix}
\phi_{t+1} \\
\theta_{t+1} \\
\psi_{t+1}
\end{bmatrix} = 
\begin{bmatrix}
\phi_{t} \\
\theta_{t} \\
\psi_{t}
\end{bmatrix} = 
\Delta t
\left(
T_\Theta(\Theta_t)
\begin{bmatrix}
p_t \\ q_t \\ r_t
\end{bmatrix}
\right)
+
\frac{(\Delta t)^2}{2}
\left(
T_\Theta(\Theta_t)
\begin{bmatrix}
\dot{p}_t \\ \dot{q}_t \\ \dot{r}_t
\end{bmatrix} 
+
\dot{T}_\Theta(\Theta_t)
\begin{bmatrix}
p_t \\ q_t \\ r_t
\end{bmatrix} 
\right)
```

The source for these linear and angular velocity transformations can be found in many papers and Fossen 2.2. The inclusion of the angular acceleration in the Euler angle update is somewhat non-standard, but comes from differentiating the expression for the Euler rates:

```math
\dot{\Theta}_t = T_{\Theta}(\Theta_t) \omega_t \quad \ddot{\Theta}_t = \dot{T}_{\Theta}(\Theta_t) \omega_t + T_{\Theta}(\Theta_t) \dot{\omega}_t
```

The following terms in the body frame are simpler to deal with.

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
\dot{u}_{t} \\ \dot{v}_{t} \\ \dot{w}_{t}
\end{bmatrix}
```

```math
\begin{bmatrix}
p_{t+1} \\ q_{t+1} \\ r_{t+1}
\end{bmatrix}
=
\begin{bmatrix}
p_t \\ q_t \\ r_t
\end{bmatrix}
+
\Delta t
\begin{bmatrix}
\dot{p}_{t} \\ \dot{q}_{t} \\ \dot{r}_{t}
\end{bmatrix}
```

```math
\begin{bmatrix}
\dot{u}_{t+1} \\ \dot{v}_{t+1} \\ \dot{w}_{t+1}
\end{bmatrix}
=
\begin{bmatrix}
\dot{u}_{t} \\ \dot{v}_{t} \\ \dot{w}_{t}
\end{bmatrix}
```

For more information about these transformations, see Fossen chapter 2.2.

## Control Matrix $G$
The state evolves not only according to kinematics, but also the kinetics / dynamics of the rigid body underwater and with control forces acting on the body. The dynamics of the vehicle are written as:

```math
M\dot{v} + C(v)v + D(v)v + g(\eta) = \tau
```

We use this equation to get information about the body's acceleration through:
```math
\dot{v} = M^{-1}\left(\tau - g(\eta) - D(v)v - C(v)v\right)
```
where $\dot{v}$ is the body-frame linear and angular acceleration.