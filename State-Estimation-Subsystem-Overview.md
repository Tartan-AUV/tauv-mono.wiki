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

$$
\begin{bmatrix}
x_{t+1} \\
x_{t+1} \\
\end{bmatrix}
$$