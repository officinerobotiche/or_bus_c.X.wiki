Every single frame have this specific construction:
![ecosystem](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/unav-frame-2.png)

* **LNG** - Length of frame;
* **OPTION** - Type of frame (Request, ACK,NACK)
* **TYPE** - Which type of frame is sent;
* **COMMAND** - Command of frame message;
* **DATA** - Data of frame.

#Frames
In this library are defined different frames to send and receive all information from the board:
* [System](Frames-System)
* [Peripherals](Frames-Peripherals)
* [Motors](Frames-Motors)
* ...

# Build a Frame
In general to build a frame exist the `createPacket` function. 
```c
packet_information_t createPacket(unsigned char command, 
        unsigned char option, unsigned char type, message_abstract_u * packet, size_t len);
```
An easy way to build a frame is to use one of these fourth define:
```c
#define CREATE_PACKET_DATA(cmd, type, data) createPacket((cmd), PACKET_DATA, (type), &(data), sizeof(data))
#define CREATE_PACKET_RESPONSE(cmd, type, x) createPacket((cmd), (x), (type), NULL, 0)
#define CREATE_PACKET_ACK(cmd,type) CREATE_PACKET_RESPONSE(cmd, type, PACKET_ACK)
#define CREATE_PACKET_NACK(cmd,type) CREATE_PACKET_RESPONSE(cmd, type, PACKET_NACK)
```
