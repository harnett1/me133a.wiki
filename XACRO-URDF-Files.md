We wanted to have the ability to hit the ball with an actual paddle but were unable to find a URDF for a 7DOF arm attached to a paddle online. Using Solidworks, we made a simple 7 DOF arm with a paddle attached to the end of it. Every joint was mated using a concentric mate (along with other mates such as the coincident mate to keep things in place) to ensure that the joints are revolute.

## URDF to XACRO

In order to import the model to Gazebo, we used the Solidworks to URDF exporter to define all the individual links and get a URDF file for the arm along with the meshes and STL files for each link. We then had to edit the URDF in the following ways to convert it to an XACRO file, which Gazebo wanted to upload the model:
1. Add a world-frame joint (`world` and `locate`) to attach the base_link to the world.
2. Add a tip-frame joint (`tip` and `attach-tip`) to attach `Link7` to the tip.
3. Add hardware interfacing for each joint with the motors after joint declarations. For example:
`<ros2_control name="GazeboSystem" type="system">`
`<hardware>`
      `<plugin>gazebo_ros2_control/GazeboSystem</plugin>`
    `</hardware>`

    `<joint name="theta1">`
      `<state_interface   name="position"/>`
      `<state_interface   name="velocity"/>`
      `<command_interface name="velocity"/>`
    `</joint>`

    `|`
    `|`
    `|`

  `</ros2_control>`

4. Add plugin for Gazebo to connect to ROS
`  <gazebo>
    <plugin name="gazebo_ros2_control" filename="libgazebo_ros2_control.so">
      <parameters>$(find gazebodemo)/config/sevenDOF_control_parameters.yaml</parameters>
    </plugin>
  </gazebo>
`

## Issues with Implementation

The first arm made turned out to be incredibly small when loaded into Gazebo and the paddle was not exported as a part of `Link7`. After the arm was resized, it turned out to be too big in Gazebo and the exporter did not correctly create the origins for individual parts. The arm was resized once again but the exporter still created incorrect origins for the individual parts of the arm. We were unable to find the reason for why the first arm exported correctly with all the coordinate frames placed correctly while the second and third arms were exported incorrectly. We could have manually set the origins of each part to the desired locations in Gazebo to fix the incorrect export but decided to prioritize working on the tracking of the ball.