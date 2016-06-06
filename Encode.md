![encoder](images/unav-encoder.png)

# Example
To send a message you have an order to follow:

1. Save all frames in `packet_information_t`;
2. Encode all frames and save in `packet_t` message;
3. Convert the `packet_t` message in a array of `unsigned char`;

```c
#define SIZE_BUFF_FRAMES 2
// Buffer to save the message
unsigned char BufferTx[MAX_BUFF_TX];
// Packet
packet_t receive;

void main(void){
    // list of frames to send
    packet_information_t frames[SIZE_BUFF_FRAMES];

    orb_message_init(&receive);           ///< Initialize buffer serial error
    orb_frame_init();                     ///< Initialize hash map packet

    frames[0] = ...;
    frames[1] = ...;

    // Packet with all frames
    packet_t packet = encoder(&frames[0], SIZE_BUFF_FRAMES);

    //Build a message to send
    build_pkg(BufferTx, packet);

    // Function to send
    ...
    ...
}
```
