![ecosystem](images/unav-messages.png)

The message have a specific construction:
* **HEADER** - Open character;
* **LNG** - Length of message;
* **DATA** - Collection of all frames;
* **CKS** - Checksum message.

In the **DATA** we can add different [frames](Frames) and the structure for a message is explained in this picture

![ecosystem](images/unav-frames.png)

# Definition messages

All information about length, buffer and time are defined in `packet_t` struct. With this struct the library can [encode](Encoder) and [decode](Decoder) all frames received.

The `union _message_abstract_u` collect all tipe of [frames](Frames) available, whit this feature is easy to [decode](Decoder) a generic message received.

All definition about the packet are collected on the file [packet.h](https://github.com/officinerobotiche/or_bus_c.X/blob/develop/includes/packet/packet.h).