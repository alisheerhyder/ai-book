---
id: gazebo-basics
title: Gazebo Basics
---

Gazebo is a powerful 3D robotics simulator that allows you to test and train robots in a virtual environment before deploying them in the real world. It provides a physics engine, a graphical interface, and sensor simulation.

### Key Features

- **Physics Engine:** Gazebo uses a choice of physics engines (like ODE, Bullet, Simbody) to simulate realistic forces, gravity, and collisions.
- **Robot Models:** You can import robot models in formats like URDF and SDF (Simulation Description Format).
- **World Files:** Environments are defined in `.world` files, which are XML files that specify the layout, objects, lighting, and physics properties.
- **Sensors:** Gazebo can simulate a wide variety of sensors, including:
  - Cameras (mono and stereo)
  - LiDAR and laser scanners
  - IMUs (Inertial Measurement Units)
  - GPS
  - Contact and force/torque sensors
- **Plugins:** You can extend Gazebo's functionality with custom plugins for sensors, actuators, and world control.

### Gazebo and ROS2

Gazebo is tightly integrated with ROS2 through the `ros_gz` packages. This allows you to:

- Spawn a ROS2-controlled robot in a Gazebo world.
- Use ROS2 topics to send motor commands to the simulated robot.
- Receive simulated sensor data on ROS2 topics.
- Control the simulation itself (e.g., pause, reset) from ROS2.

**Example: Spawning a Robot**
```bash
# Launch a Gazebo world
ros2 launch gazebo_ros gzserver.launch.py

# Launch the Gazebo client GUI
ros2 launch gazebo_ros gzclient.launch.py

# Spawn a robot from a URDF file
ros2 run gazebo_ros spawn_entity.py -entity my_robot -file my_robot.urdf -x 0 -y 0 -z 1
```

### SDF vs. URDF

While ROS primarily uses URDF, Gazebo's native format is SDF. SDF is a superset of URDF and provides more simulation-specific features, such as defining worlds and more detailed sensor properties. For complex simulations, it's common to convert a URDF to SDF or use XACRO to generate both from a common source file.
