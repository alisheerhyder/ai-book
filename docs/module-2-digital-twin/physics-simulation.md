---
id: physics-simulation
title: Physics Simulation
---

A key component of a high-fidelity digital twin is the accurate simulation of physics. This allows the virtual robot to interact with its environment in a way that closely mirrors the real world, which is crucial for testing algorithms for manipulation, navigation, and human-robot interaction.

### Physics Engine

The physics engine is the core of the simulation, responsible for calculating the effects of forces, torques, and collisions on the objects in the world.

- **Dynamics:** The engine computes the motion of objects based on their mass, inertia, and the forces applied to them. This includes gravity, friction, and contact forces.
- **Collision Detection:** It detects when two or more objects are intersecting. This can be done using simple geometric shapes (like spheres, boxes, and cylinders) for performance, or complex meshes for accuracy.
- **Constraints:** The engine enforces constraints, such as the limits of a robot's joints or the non-penetration of solid objects.

### Realism vs. Performance

There is often a trade-off between the realism of the simulation and its performance.

- **High-Fidelity:** A highly realistic simulation will use complex collision meshes, a small time step, and advanced solvers to accurately model contact physics. This is computationally expensive but necessary for tasks like simulating a robot hand grasping a complex object.
- **High-Performance:** A faster simulation might use simpler collision geometries, a larger time step, and less accurate solvers. This is often sufficient for tasks like mobile robot navigation in a relatively simple environment.

### Parameters to Tune

In simulators like Gazebo, you can tune various physics parameters in the `.world` file:

- **`time_step`:** The duration of each simulation step. Smaller values lead to more accuracy but slower performance.
- **`iters`:** The number of solver iterations per step. More iterations improve the accuracy of constraint resolution.
- **`sor`:** The successive over-relaxation parameter, which can help with the stability of joint constraints.
- **Contact Properties:** You can define the friction and restitution (bounciness) coefficients for surfaces.

```xml
<physics type="ode">
  <max_step_size>0.001</max_step_size>
  <real_time_factor>1</real_time_factor>
  <real_time_update_rate>1000</real_time_update_rate>
  <ode>
    <solver>
      <type>quick</type>
      <iters>50</iters>
      <sor>1.3</sor>
    </solver>
    <constraints>
      <cfm>0.0</cfm>
      <erp>0.2</erp>
      <contact_max_correcting_vel>100.0</contact_max_correcting_vel>
      <contact_surface_layer>0.001</contact_surface_layer>
    </constraints>
  </ode>
</physics>
```
This level of control allows you to tailor the simulation to the specific needs of your application.
