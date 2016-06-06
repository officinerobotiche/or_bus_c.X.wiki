# Messages

![ecosystem](images/unav-messages.png)

The message have a specific construction:
* **HEADER** - Open character;
* **LNG** - Length of message;
* **DATA** - Collection of all frames;
* **CKS** - Checksum message.

In the **DATA** we can add different [frames](Frames) and the structure for a message is explained in this picture

![ecosystem](images/unav-frames.png)

# Receive and decode a message

1. Wait and save all `unsigned char`
2. Transform array of `unsigned char` in `packet_t` message
3. Transform `packet_t` message in a list of frames saved in `packet_information_t`;

```c
#define SIZE_BUFF_FRAMES 7
packet_information_t list_data[SIZE_BUFF_FRAMES];
size_t len = 0;
// Packet
packet_t receive;

/*
 * This function is called every char is received from the bus
 */
void decode(unsigned char received){
    if (decode_pkgs(received)) {
        if(parser(&receive, &list_data[0], &len) && len != 0){
            /// Parsing complete
            ...
            ...
        } else {
            /// Parsing error
            ...
            ...
        }
    } else {
        /// Decode error
        ...
        ...
    }
}

void main(void){
    orb_message_init(&receive);           ///< Initialize buffer serial error
    orb_frame_init();                     ///< Initialize hash map packet

    ...
    ...
    ...
}
```