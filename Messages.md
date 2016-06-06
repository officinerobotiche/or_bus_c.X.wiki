# Messages

![ecosystem](images/unav-messages.png)

The message have a specific construction:
* **HEADER** - Open character;
* **LNG** - Length of message;
* **DATA** - Collection of all frames;
* **CKS** - Checksum message.

In the **DATA** we can add different [frames](Frames) and the structure for a message is explained in this picture

![ecosystem](images/unav-frames.png)

# Encode and send a message
To send a message you have an order to follow:

1. Save all frames in `packet_information_t`;
2. Encode all frames and save in `packet_t` message;
3. Convert the `packet_t` message in a array of `unsigned char`;

```c
#define SIZE_BUFF_FRAMES 2
// Buffer to save the message
unsigned char BufferTx[MAX_BUFF_TX];
// list of frames to send
packet_information_t frames[SIZE_BUFF_FRAMES];

frames[0] = ...;
frames[1] = ...;

// Packet with all frames
packet_t packet = encoder(&frames[0], SIZE_BUFF_FRAMES);

//Build a message to send
build_pkg(BufferTx, packet);
```

# Receive and decode a message