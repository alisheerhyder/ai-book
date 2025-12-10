---
id: ros2-overview
title: ROS2 Overview
---

The Robot Operating System 2 (ROS2) is a set of software libraries and tools for building robot applications. It is a complete redesign of ROS1 that addresses the needs of modern robotics, including multi-robot systems, real-time control, and commercial-grade security.

### Key Concepts

- **Nodes:** The fundamental units of computation in a ROS2 system. Each node is responsible for a specific task.
- **Topics:** Named buses over which nodes exchange messages. Topics have a publisher/subscriber communication model.
- **Services:** A request/reply communication model where a client node sends a request to a server node and waits for a response.
- **Actions:** A long-running, feedback-enabled version of services, suitable for tasks like navigation or manipulation.
- **Parameters:** A way to configure nodes at runtime without modifying code.

### Why ROS2?

- **Improved Architecture:** Built on top of the Data Distribution Service (DDS) standard, providing reliable and efficient communication.
- **Real-Time Support:** Designed to support real-time control loops and deterministic execution.
- **Enhanced Security:** The SROS2 (Secure ROS2) framework provides authentication, encryption, and access control.
- **Cross-Platform:** Supports Linux, macOS, and Windows.
- **Vibrant Community:** A large and active community contributes to a rich ecosystem of packages and tools.
