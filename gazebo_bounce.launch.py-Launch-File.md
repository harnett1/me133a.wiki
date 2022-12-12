This launch file instantiates the Gazebo world and objects in it, as well as their nodes. For this project, the robot, walls, and ball are the important nodes included. Recall that Gazebo sends to/receives data from objects through these instantiated nodes.

### `generate_launch_description()`

Locates the model files (URDF/XACRO or SDF) for the world and its objects. A `slowtime.world` is configurable, meaning it moves at 1/3 the time. This is also where the XACRO files for the arm are read and parsed.

The objects' `Node` instances are created, taking in the name, package, executable, and other relevant information of the objects. This is where nodes for the walls, ball, and arm are generated to spawn the corresponding objects. Control loaders for the joint state broadcaster and velocity controller are also created. Finally, nodes for tracking (`trackgui` as its executable) and bouncing the ball (`bounce` executable) are also generated.

The function returns these controllers, publishers, and nodes.