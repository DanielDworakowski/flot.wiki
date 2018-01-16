The software architecture is largely separated into two section:

1. On-Board
2. Host

[Placeholder for Architectural Diagram]

***

# On-Board
The prototype platform is based on the Raspberry Pi Zero W
* Programming Language: Python 2
* Essential Libraries: Rospy, PiCamera, PyBluez

***

# Host
The host platform will be handling higher-level controls, such as with neural networks.
* Programming Language: Python 3
* Essential Libraries: PyTorch, OpenCV, Pyro4

The host also has a separate stack for interfacing with ROS
* Programming Language: Python 2
* Essential Libraries: Rospy, Pyro4

Communication between the two stacks are performed through Pyro4