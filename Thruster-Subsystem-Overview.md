# Summary
The thrusters system is in the `tauv_vehicle/thrusters` directory and contains all the required services for listening for force controls and executing them via the robot's thrusters.

# Order of Operations
In order of highest to lowest level, when a thruster spins, the following happens:
1. A target body-frame wrench is published to `gnc/target_wrench` by a controller
2. The thruster manager receives a target wrench and publishes individual thruster target forces
3. The thruster node commands converts individual thruster forces to PWM signals
4. The thruster node sends the PWM signals to the maestro servo controller
5. The thrusters spin

### Step 1
A motion controller (whether it be a PID controller, MPC, LQR, etc.) publishes its control command in the form of a wrench, which is a 6-vector containing a 3D force and torque, and this vector is represented in the body frame.

### Step 2
The body-frame wrench represents the desired force that the vehicle exerts on the water. This must be decomposed into individual forces that each thruster outputs. This is done by using the Thruster Allocation Matrix (TAM). For $n$ thrusters, the TAM $T$ serves as a mapping that left-multiplies a vector of $n$ individual thruster forces and outputs the total resultant wrench. In our case, $T$ has shape $(6 \times 8)$ since there are 8 thrusters and we expect a 6-vector out. 

$$
T = [t_1, \dots, t_n] \quad t_i =
\begin{bmatrix}
f \\
r \times f
\end{bmatrix}
$$

where $f$ is the unit force vector (in body frame) out of the thruster and $r$ is the moment arm, i.e. location of the thruster w.r.t. the body origin. We see that $\vec{w} = T\vec{u}$ where $\vec{w}$ is the resultant wrench. We are interested in the inverse, i.e. getting the vector of individual thruster forces $\vec{u}$ from the body wrench, so we take the pseudo-inverse of $T$ and write $\vec{u} = T^{\dagger}\vec{w}$. $T^{\dagger}$ is called the inverse TAM (iTAM). 

For more information on control allocation see Fossen chapter 12.3.

### Step 3
Once we have a desired force for a given thruster, we must convert the force into the PWM signal which will produce that force. This is done by using the thruster model as created by data from Blue Robotics or our own testing. This data has data points for (PWM, thrust) pairs, and we fit a quadratic model to this data. The model used changes based on battery voltage, so the output PWM is a function of desired thrust and current battery voltage.

### Step 4
Finally, once a desired PWM signal is generated, we send this signal to the maestro servo controller which executes it on the actual actuator. As evidenced by its name, the maestro servo controller is responsible for sending PWM not only to thrusters but also to servo motors. Pay careful attention to the units that the maestro is expecting PWM in (quarter-microseconds) as opposed to what the model outputs (microseconds).