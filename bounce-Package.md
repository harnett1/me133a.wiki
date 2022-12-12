This package was the given package for initializing a bouncing ball node. As such, documentation will be brief.

## `DemoNode` Class

This initializes a spawn client, place client, and their corresponding loggers. The desired model path (in this case, one for a ball) is read from. This class also keeps track of active requests to and from the node.

### `shutdown()`

Shuts down the node and its timer.

### `spin()`

Runs the object while no messages requesting for shutdowns are active.

### `spawn()`

Creates a spawn request.

### `delete()`

Deletes a request

### `place()`

Creates the pose and twist for the node by creating `Point`, `Vector`, `Pose`, and `Twist` objects that affect the motion of the node object. For a ball, this is the bouncing motion.

### `cb_links()`

Receives the actual states from Gazebo and extracts the node object's position and velocity from the message.