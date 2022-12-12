Our approach to creating splines and tracking/hitting the ball are some of the cool features we spent the most time on.

## Calculating Trajectories: Polynomial Interpolation

To actually calculate a trajectory from Point A to Point B, we decided to use the method of polynomial interpolation. We set our y-matrix with time and position values of our desired stop and start points. 

![](https://github.com/harnett1/me133a/blob/main/report_images/polynomial_interpolation_equations.png)
Image taken from report.

We created a function to solve for the polynomial spline coefficients, `Trajectory.getSplineCoeffs()`. This function takes in the y-matrix (seen in Figure 6) as an argument and creates the polynomial matrix. It then uses a pseudoinverse to calculate the coefficient matrix. In every segment, we chose to reset to a known location (-0.6, 0.1, 0.0) to mimic resetting a player’s racket position after a hit in squash. This was also ideal since every ball could be tracked from a known starting position that the joints could comfortably approach. Our code is set up such that it is easy to change the start position, in order to allow users to choose to start a new segment from the previous position of the robot rather than our reset point. 

The computation of the trajectory and spline along with the inverse kinematics to find the respective joint positions and the motion to those positions all occurs in the `evaluate()` function of the Trajectory class. This function is periodically called to create motion in the arm. In the beginning of the `evaluate()` funcion, the y-matrix for polynomial interpolation is created with the starting point being (-0.6, 0.1, 0.0) and the ending point being the current `x,y,z` coordinates of the ball. The function `getSplineCoeffs()` is then called to get the coefficients of the spline from the start point to the end point. We then use the coefficients to actually define the spline for the position and velocity of the tip in the `x, y, and z` directions. We have 6 separate splines as a result - 3 for position (`x`) and 3 for velocity (`xdot`). We chose to use a weighted Jacobian inverse with `gamma = 0.1` and calculated `qdo`t using the explicit inverse kinematics formula `qdot = J^-1(xdot + lambda*xerror)`. We calculated the joint positions with `q = q + qdot*dt` and used the `Trajectory.setjoints()` function to actually move the arm to these positions. The `evaluate()` function therefore handles the responsibility of moving the arm as desired.

### Testing in `Matplotlib`

This method was first tested with `Matplotlib` to visually validate the splines generated. See the code [here](https://github.com/harnett1/me133a/blob/2e3dcc6be596120d8c6ad00d2340523f7c1bea0b/plot_trajectories.ipynb).

### Callback timing issues

There are certain positions in the squash court that our stationary robot cannot reach. In order to prevent the robot from unnecessarily overextending and running into singularities, we wanted to control when `evaluate()` was called within the `GazeboNodeInterface.cb_gazebo()` function. We also mistakenly thought that calling `evaluate()` on the 10ms clock would result in unnecessary overwriting of previous calls to evaluate().

## Tracking and Meeting the Ball

We spent a lot of time trying to figure out how to time the calls to `evaluate()` and came up with a time-based, distance-based, and velocity and distance-based approach. We ultimately ended up adopting the distance-based approach only.

### Timing Approach

We put an `if` statement around `evaluate()` so that it only runs every one second. This did not work because our robot arm was still moving around between runs of `evaluate()`. We realized this was because we interpreted the way `evaluate()` works incorrectly and also miswrote our function. We noticed that, in Homework 6, `evaluate()` is called by the GeneratorNode class every time step. 

Therefore, we made a few other changes to our evaluate() function and the location where the function was called to mimic the structure used in the set. We added in code at the top of the `evaluate()` function to reset the time for each segment. We also made sure to compute `qd`, `qddot`, the command velocities and build the command message in `cb_gazebo()` regardless of whether or not `evaluate()` was called. These changes forced the robot to maintain its position between calls of `evaluate()` and allowed us to achieve our desired behavior. 

## Distance Approach

We only want to call `evaluate()` when the ball is within a certain distance from the arm. This is to prevent the unnecessary evaluation of positions that result in singularities. We calculated the distance between the ball and where the arm is at (the origin). Currently, if this distance is within 2 meters of the robot, we run `evaluate()`. 

Another way we tried to solve this problem was by slowing down the trajectory (i.e. modifying the spline accordingly) if the ball was close to the arm (ex. within 0.25 meter away).  We initially attempted this approach with multiple flags that were initialized in the `GeneratorNode` class. We had one flag called `self.slow` which was meant to indicate when the ball was within a certain distance of the origin. Once it entered this radius, the `self.slow` flag was set to `True` and a slow spline was started from the arms current position to wherever the ball was in the next several ticks. 
We hoped that this would create a slow and continuous motion with the tip tracking the ball; our logic was that a spline would be created, the joints would be set to move to the positions accordingly but at a very slow pace, and at the next tick the process would repeat and override the old spline. We had a second flag called `self.hit` that would be set to `True` once the ball was within a much closer range to the origin so that we could begin a faster spline and meet the ball. In the end, the flags did not add much accuracy to our arm.


## Distance and Velocity Approach

When the ball gets hit or bounces off a wall, it moves in a pure parabolic motion because we created ideal conditions in Gazebo and the only force acting on the ball is gravity when it is not in contact with anything. We attempted to use this fact to track the ball’s position and velocity and predict where it would be in the next few seconds. At first, we decided to set two checkpoints - one at a 1 meter radius from the origin and another at a 3 meter radius from the origin. We used the outer radius as the distance at which we would actually start detecting the ball. At that point, we used the ball’s position and velocity to predict its path and find the location and time at which it would intersect the inner sphere. We then created a single spline from the paddles current position to the intersection location and set a time constraint so that the arm would move to the ball at the correct time and make the hit. We wrote out the code but this approach took too long to debug as there were multiple different factors that could have been the issue so we opted to try a simpler approach.

![](https://github.com/harnett1/me133a/blob/main/report_images/projectile_equations.png)
Image taken from report.
