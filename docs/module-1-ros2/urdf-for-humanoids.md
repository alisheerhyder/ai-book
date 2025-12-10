---
id: urdf-for-humanoids
title: URDF for Humanoids
---

The Unified Robot Description Format (URDF) is an XML format for representing a robot model. In ROS, URDF is a cornerstone for simulation, visualization, and collision detection.

### Core Elements

A URDF file is made up of `<link>` and `<joint>` elements.

- **`<link>`:** Describes a rigid part of the robot, including its visual geometry, collision geometry, and inertial properties.
  - **`<visual>`:** The visual appearance of the link (e.g., a mesh file).
  - **`<collision>`:** The geometry used for collision detection.
  - **`<inertial>`:** The mass and inertia of the link.

- **`<joint>`:** Connects two links and defines their relative motion.
  - **`type`:** Can be `revolute`, `continuous`, `prismatic`, `fixed`, `floating`, or `planar`.
  - **`<parent>` & `<child>`:** The two links connected by the joint.
  - **`<origin>`:** The transform from the parent link to the joint.
  - **`<axis>`:** The axis of rotation or translation for the joint.
  - **`<limit>`:** Specifies the joint's range of motion.

### Humanoid URDF Example

A URDF for a humanoid robot is a complex tree of links and joints, starting from a base link (e.g., the pelvis) and branching out to the torso, arms, legs, and head.

```xml
<robot name="my_humanoid">
  <!-- Base Link -->
  <link name="pelvis">
    <visual>
      <geometry>
        <mesh filename="package://my_robot_description/meshes/pelvis.dae"/>
      </geometry>
    </visual>
    <collision>
      <geometry>
        <mesh filename="package://my_robot_description/meshes/pelvis.stl"/>
      </geometry>
    </collision>
    <inertial>
      <mass value="5.0"/>
      <inertia ixx="0.1" ixy="0.0" ixz="0.0" iyy="0.1" iyz="0.0" izz="0.1"/>
    </inertial>
  </link>

  <!-- Torso Link -->
  <link name="torso">
    ...
  </link>

  <!-- Joint connecting pelvis and torso -->
  <joint name="spine_joint" type="revolute">
    <parent link="pelvis"/>
    <child link="torso"/>
    <origin xyz="0 0 0.1" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1.57" upper="1.57" effort="100" velocity="1.0"/>
  </joint>

  <!-- ... more links and joints for arms, legs, head, etc. -->
</robot>
```

### XACRO

For complex robots, writing URDF by hand is tedious. **XACRO (XML Macros)** is a macro language that simplifies the process by allowing you to create reusable templates and define variables.
