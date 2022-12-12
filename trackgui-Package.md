The `trackgui` package executes the main functions of the project: the ball tracking and spline following behaviors of the arm.

## `GazeboInterfaceNode` Class

This class creates a node (including initializing its subscriber, publisher, and logger) that connects the state data of the arm with other nodes, such as the ball's. Here, a `Trajectory` object is created so that the information received from messages the arm subscribes to can be used to change its trajectory.

### Key Attributes
 
* Subscriber to state of ball
* `Trajectory` object
* Joints names (and number of DOFs)
* Flags indicating outer/inner sphere tracking of ball
* Publisher to velocity controller of joints
* Subscriber to actual joint states from Gazebo

### `cb_gazebo()`

This callback function receives information about the robot's joint states and calls `Trajectory.evaluate()` to update the arm's joint positions. `evaluate()` is only called when the ball is within a certain distance of the robot (around 1m - 0.5m proved successful) in order to prevent unnecessary evaluation of singularities. 

### `cb_links()`

This callback function receives link states from Gazebo. Specifically, it looks for any messages from the ball about its position and velocity, then grabs those values and updates the corresponding data in the class' attributes. This information will be updated to `Trajectory.evaluate()` once `cb_gazebo()` is called again.


## `Trajectory` Class

Here, the desired joint positions are calculated and changed. Information about actual joint states and states of other nodes are read in from `GazeboNodeInterface` in `evaluate()`. See the [`Trajectories and Path Planning Algorithms`](https://github.com/harnett1/me133a/wiki/Trajectories-and-Path-Planning-Algorithms) page for details the theory behind the polynomial interpolation calculations in both functions.

### Key Attributes
* KinematicChain object
* Variables holding spline data and time
* Highest degree of spline
* Convergence bandwidth

### `evaluate()`

This function implements the main algorithm for computing the spline and changing the joint positions accordingly. To calculate the spline, it takes in variables related to timing, the position/velocity of the ball, and indicator variables that allow for slower and faster changes in joint states depending on how close the robot is to the ball. Specifically, the destination point in the `A_matrix` is updated to the ball's position.

Additional features: A weighted inverse Jacobian is also used to ensure that calculations for singular points do not blow up the desired joint positions. For best performance, using a 3rd degree polynomial was also used. a 5th degree caused the arm to become unstable. Moreover, a convergence bandwidth of `lambda = 10` proved best.

### `jointnames()`

Returns the names of the joint names for the URDF.


### `getSplineCoeffs()`

This function computes the coefficients for the spline. It takes in the time values and coordinates for each point desired to be hit in the spline.