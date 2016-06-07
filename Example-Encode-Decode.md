In this example you can see a complete [decoding](Decode) and [encoding](Encode) a new [message](Messages). The steps are:

1. Wait and save all `unsigned char`;
2. Transform array of `unsigned char` in `packet_t` message;
3. Transform `packet_t` message in a list of frames saved in `packet_information_t`
4. Read all `packet_information_t` and build all new response to send back;
5. Encode all frames and save in `packet_t` message;
6. Convert the `packet_t` message in a array of `unsigned char`
 
```c
#define SIZE_BUFF_FRAMES 7
//List of frames
packet_information_t list_data[SIZE_BUFF_FRAMES];
// Buffer to save the message
unsigned char BufferTx[MAX_BUFF_TX];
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

            // Packet with all frames
            packet_t packet = encoder(&list_data[0], len);
            //Build a message to send
            build_pkg(BufferTx, packet);
            // Function to send
            ...
            ...
        } else {
            /// Parsing error
            ...
            ...
        }
    } else {
        /// Decode incomplete
        ...
        ...
    }
}

/*
 * Send message type foo
 */
void send_frame_foo(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    message_abstract_u send;
    ...
    list_send[(*len)++] = CREATE_PACKET_DATA(info->command, info->type, send);
}

/*
 * Save message type foo
 */
void save_frame_foo(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    ...
    list_send[(*len)++] = CREATE_PACKET_ACK(info->command, info->type);
}

void main(void){
    orb_message_init(&receive);           ///< Initialize buffer serial error
    orb_frame_init();                     ///< Initialize hash map packet
    // Initialize parsing reader
    set_frame_reader(HASHMAP_FOO, &send_frame_foo, &save_frame_foo);
    ...
    ...
    ...
}
```