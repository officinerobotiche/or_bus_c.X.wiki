When you want send a [frame](Frames) you must build a [message](Messages), and inside every messages you can add different [frames](Frames).

A message is a collection of different frames, in general the structure of a message or a frame are explained in:
* [Messages](Messages)
* [Frames](Frames)

## Messages
The OR_BUS_C use a message to communicate with the other boards. All messages have this specific construction.

![ecosystem](images/unav-messages.png)
The message have a specific construction:
* **HEADER** - Open character;
* **LNG** - Length of message;
* **DATA** - Collection of all frames;
* **CKS** - Checksum message.

[read more ...](Messages)

## Frames
Every message is a collection of frames, saved inside  **DATA** .
![ecosystem](images/unav-frame-2.png)
All frames have this construction:
* **LNG** - Length of frame;
* **OPTION** - Type of frame (Request, ACK,NACK)
* **TYPE** - Which type of frame is sent;
* **COMMAND** - Command of frame message;
* **DATA** - Data of frame.

[read more ...](Frames)
