# Gettin Started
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