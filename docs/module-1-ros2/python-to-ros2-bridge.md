---
id: python-to-ros2-bridge
title: Python to ROS2 Bridge
---

While ROS2 is a powerful framework, many AI and machine learning libraries are written in pure Python. To integrate these with a ROS2 system, a "bridge" is needed to translate between standard Python data types and ROS2 messages.

### The Challenge

- **ROS2 Messages:** ROS2 uses a specific set of message types (e.g., `std_msgs/String`, `sensor_msgs/Image`) for communication between nodes.
- **Python Data Types:** AI libraries typically work with native Python types like strings, NumPy arrays, and PIL Images.

A bridge node subscribes to ROS2 topics, converts the messages into Python data types, and then passes them to the AI logic. The reverse process is used to publish the output of the AI logic back onto a ROS2 topic.

### Example: Image Processing Bridge

Let's consider a bridge that takes a ROS2 `sensor_msgs/Image` message, converts it to an OpenCV image for processing, and then publishes the result.

**Bridge Node (Conceptual):**
```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2

class ImageBridge(Node):
    def __init__(self):
        super().__init__('image_bridge')
        self.bridge = CvBridge()
        self.subscription = self.create_subscription(
            Image,
            'input_image',
            self.image_callback,
            10)
        self.publisher = self.create_publisher(Image, 'output_image', 10)

    def image_callback(self, msg):
        # Convert ROS2 Image to OpenCV image
        cv_image = self.bridge.imgmsg_to_cv2(msg, 'bgr8')

        # --- AI Processing Logic ---
        # (e.g., run object detection)
        processed_image = self.run_detection(cv_image)
        # -------------------------

        # Convert OpenCV image back to ROS2 Image
        output_msg = self.bridge.cv2_to_imgmsg(processed_image, 'bgr8')
        self.publisher.publish(output_msg)

    def run_detection(self, image):
        # Placeholder for AI model inference
        # (e.g., using TensorFlow, PyTorch, etc.)
        # For demonstration, we'll just draw a rectangle
        cv2.rectangle(image, (100, 100), (300, 300), (0, 255, 0), 3)
        return image

def main(args=None):
    rclpy.init(args=args)
    bridge = ImageBridge()
    rclpy.spin(bridge)
    rclpy.shutdown()
```

### `cv_bridge`

The `cv_bridge` package is a crucial tool for this process, providing a seamless conversion between `sensor_msgs/Image` and OpenCV images.
