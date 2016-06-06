This library use the call of function techniques to encode and decode all frames in a message. With this feature these function are non-blocking and the microcontroller can execute other functions in the same times.

To use this library you must know three different type of operation:
* Initialisation - Initialisation of this library
* [Encode](Encode) - Encode different frames and send a message
* [Decode](Decode) - Receive a message and decode all frames

# Initialisation
When you use this library before you must initialise the `orb_message_init` with a `packet_t` reference. The messages decoder function will use this `packet_t` to save all `unsigned char` received from the bus (serial, I2C, SPI, etc etc).

The role of `set_frame_reader` function initialise the function to decode when received a particolare **type** message.

## Example
This is a example to initialise two different type of frames.

```c
// Packet
packet_t receive;

/*
 * Send message type foo_1
 */
void send_frame_foo_1(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    ...
}

/*
 * Save message type foo_1
 */
void save_frame_foo_1(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    ...
}

/*
 * Send message type foo_2
 */
void send_frame_foo_2(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    ...
}

/*
 * Save message type foo_2
 */
void save_frame_foo_2(packet_information_t* list_send, 
                          size_t* len, packet_information_t* info) {
    ...
}

void main(void){
    orb_message_init(&receive);           ///< Initialize buffer serial error
    orb_frame_init();                     ///< Initialize hash map packet
    // Initialize parsing reader foo_1
    set_frame_reader(HASHMAP_FOO_1, &send_frame_foo_1, &save_frame_foo_1);
    // Initialize parsing reader foo_2
    set_frame_reader(HASHMAP_FOO_1, &send_frame_foo_2, &save_frame_foo_2);
    ...
    ...
    ...
}
```