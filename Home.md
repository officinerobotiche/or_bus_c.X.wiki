# OR_BUS_C wiki!

The OR_BUS_C is a list of function to build packets and messages to communicate with different boards.

![ecosystem](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/Ecosystem.png)

With this library you can integrate this communication library in your code.

# How it works
When you want send a message you must build a message, and inside every messages you can add different frames.

## Messages
The OR_BUS_C use a message to communicate with the other boards. All messages have this specific construction.

![ecosystem](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/unav-messages.png)
The message have a specific construction:
* **HEADER** - Open character;
* **LNG** - Length of message;
* **DATA** - Collection of all frames;
* **CKS** - Checksum message.

[read more ...](Messages)

## Frames
Every message is a collection of frames, saved inside  **DATA** .
![ecosystem](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/unav-frame-2.png)
All frames have this construction:
* **LNG** - Length of frame;
* **OPTION** - Type of frame (Request, ACK,NACK)
* **TYPE** - Which type of frame is sent;
* **COMMAND** - Command of frame message;
* **DATA** - Data of frame.

[read more ...](Frames)

# Available applications
List for all availables application that use this library:
* [ROS integration](https://github.com/officinerobotiche/ros_orbus_interface) - Integration with ROS (Robot Operative System)
* [Arduino](https://github.com/officinerobotiche/ardunav) - **COMING SOON** - Integration with Arduino
