---
id: isaac-sim-intro
title: Introduction to NVIDIA Isaac Sim
---

NVIDIA Isaac Sim is a robotics simulation toolkit built on the NVIDIA Omniverse platform. It is designed to provide a photorealistic, physically accurate, and scalable environment for developing, testing, and training AI-based robots.

### Key Features

- **Photorealistic Rendering:** Built on NVIDIA's RTX technology, Isaac Sim delivers real-time, hardware-accelerated ray tracing for stunningly realistic visuals. This is a major advantage for training and testing perception models.
- **PhysX 5:** The integrated NVIDIA PhysX 5 engine provides a high-performance and accurate simulation of rigid-body dynamics, soft bodies, and deformable materials.
- **Python-First:** The primary interface for Isaac Sim is through Python scripting, making it easy to integrate with popular AI and machine learning frameworks like TensorFlow and PyTorch.
- **ROS/ROS2 Integration:** Isaac Sim has built-in support for ROS and ROS2, allowing you to seamlessly connect your existing ROS-based robot software with the simulator.
- **Domain Randomization:** A built-in tool for domain randomization allows you to vary simulation parameters like lighting, textures, and object positions, which is crucial for creating robust perception models that can transfer to the real world.
- **Synthetic Data Generation:** A powerful pipeline for generating large, labeled datasets for training computer vision models.

### Isaac Sim vs. Other Simulators

- **vs. Gazebo:** Isaac Sim offers significantly higher-fidelity rendering and physics, but has a steeper learning curve and requires a powerful NVIDIA GPU. Gazebo is more lightweight and has a larger community in the traditional robotics space.
- **vs. Unity/Unreal:** Isaac Sim is more focused on robotics and AI workflows out-of-the-box, with built-in tools for ROS integration and synthetic data generation. While Unity and Unreal can be used for robotics, they require more custom development to achieve the same level of functionality.

### Core Architecture

- **Omniverse Kit:** The underlying platform for building applications and microservices.
- **USD (Universal Scene Description):** The file format for representing 3D scenes in Omniverse. It allows for collaborative, non-destructive editing of complex scenes.
- **Isaac Sim Core:** The Python-based API for controlling the simulation, spawning robots, and collecting data.
- **Connectors:** Bridges to other ecosystems, most notably ROS and ROS2.
