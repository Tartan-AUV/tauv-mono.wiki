# Summary
The state estimation is responsible for tracking the state (position, orientation, velocity, etc.) of the vehicle based on the fusion of different sensor readings and knowledge of vehicle dynamics (more on that later). The vehicle is treated as a rigid body for state estimation and controls purposes.

# State Vector
The state vector we wish to track throughout time consists of 15 components. The first 6 are world-frame position and orientation, denoted as $[x, y, z, \phi, \theta, \psi]$ where $x, y, z$ are the world-frame NED components of the position, and $\phi, \theta, \psi$ are the roll, pitch, and yaw (???) Euler angles of the body. The next 6 components are the body-frame linear and angular velocity, denoted as $[u, v, w, p, q, r]$ where $u, v, w$ are the body-frame NED components of linear velocity, and $p, q, r$ are the body-frame NED components of angular velocity in the standard axis-angle representation. The last 3 are the body-frame linear acceleration, denoted as $[\dot{u}, \dot{v}, \dot{w}]$. TODO re angular acceleration. 

# Extended Kalman Filter
To fuse the readings of our localization sensors, we use a discrete-time Extended Kalman Filter (EKF). Please consult the library on Kalman Filtering and EKF techniques to become familiarized. The design matrices for the EKF are outlined below for clarity. The evolution of the system is written as:

$$
\vec{x}_{t+1} = F_t \vec{x}_t + G_t \vec{u}_t
$$

where $\vec{x}$ is the state vector and $\vec{u}$ is the control vector. Let's first look at $F$

We first get the new world-frame NED position by rotating the body-frame linear velocity and acceleration into the world-frame and applying the constant-acceleration kinematic equations over our estimation interval $\Delta t$ (Note: we assume constant acceleration over this interval because it's very short). 


$$
\begin{bmatrix}
x_{t+1} \\ y_{t+1} \\ z_{t+1}
\end{bmatrix} =
R(\phi_{t}, \theta_{t}, \psi_{t})_{b}^{w}
\left( \Delta t
\begin{bmatrix}
u_t \\ v_t \\ w_t
\end{bmatrix}
\right)
+
R(\phi_{t}, \theta_{t}, \psi_{t})_{b}^{w}
\left(\frac{(\Delta t)^2}{2}
\begin{bmatrix}
\dot{u}_t \\ \dot{v}_t \\ \dot{w}_t \end{bmatrix} 
\right)
$$

Allo there.

$$
\begin{bmatrix}
x_{t+1} \\
y_{t+1} \\
z_{t+1} \\
\phi_{t+1} \\
\theta_{t+1} \\
\psi_{t+1}
\end{bmatrix} = \begin{bmatrix}
\phi_t + \left[p + qs(\phi)t(\theta) + rc(\phi)t(\theta) \right] \cdot \Delta t \\
\theta_t + \left[ qc(\phi) -rs(\phi) \right] \cdot \Delta t\\
\psi_t + \left[ q\frac{s(\phi)}{c(\theta)} + r\frac{c(\phi)}{c(\theta)} \right] \cdot \Delta t
\end{bmatrix}
$$