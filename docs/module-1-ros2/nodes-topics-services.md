---
id: nodes-topics-services
title: Nodes, Topics, & Services
---

The core of a ROS2 application is the computation graph, which consists of nodes and the communication patterns that connect them. Understanding these patterns is essential for building robust and scalable robotics systems.

### Nodes

A **node** is an executable that performs a specific task. For example, you might have a node for controlling a motor, a node for reading sensor data, and a node for planning a path. Nodes are typically written in C++ or Python.

**Example (Python):**
```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.get_logger().info('Hello, ROS2!')

def main(args=None):
    rclpy.init(args=args)
    node = MyNode()
    rclpy.spin(node)
    rclpy.shutdown()
```

### Topics

**Topics** are named buses for one-way communication. A node that produces data on a topic is a **publisher**, and a node that consumes data from a topic is a **subscriber**. This is a many-to-many communication pattern.

**Example (Python):**
```python
# Publisher
from std_msgs.msg import String

self.publisher_ = self.create_publisher(String, 'my_topic', 10)
msg = String()
msg.data = 'Hello, World!'
self.publisher_.publish(msg)

# Subscriber
from std_msgs.msg import String

self.subscription = self.create_subscription(
    String,
    'my_topic',
    self.listener_callback,
    10)

def listener_callback(self, msg):
    self.get_logger().info(f'I heard: "{msg.data}"')
```

### Services

**Services** provide a two-way, request/reply communication model. A **service server** provides a service, and a **service client** calls that service and waits for a response. This is a one-to-one communication pattern.

**Example (Python):**
```python
# Service Server
from example_interfaces.srv import AddTwoInts

def add_two_ints_callback(self, request, response):
    response.sum = request.a + request.b
    return response

self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)

# Service Client
self.client = self.create_client(AddTwoInts, 'add_two_ints')
while not self.client.wait_for_service(timeout_sec=1.0):
    self.get_logger().info('Service not available, waiting again...')

self.req = AddTwoInts.Request()
self.req.a = 2
self.req.b = 3
self.future = self.client.call_async(self.req)
```
