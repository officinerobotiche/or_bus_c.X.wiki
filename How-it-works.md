This library use the call of function techniques to encode and decode all frames in a message. With this feature these function are non-blocking and the microcontroller can execute other functions in the same times.

To use this library you must know three different type of operation:
* [Initialization](Initialization) - Initialisation of this library
* [Encode](Encode) - Encode different frames and send a message
* [Decode](Decode) - Receive a message and decode all frames

On [example to Encode-Decode](Example-Encode-Decode) you can use a mixed solution of encoding and deconding a message.

# Frame communication

When you want send one or more frames you must collect all frames in a message and send in the communication bus (ex. serial, I2C, SPI, ...).

You have two way to communicate with every busses that use this protocol:

* Send a **Request**
* Send a **Data**

Follow are explained the communication for this type of message:

## Example to Request a data
When the board receive a **Request** the board send back another frame with:

* **Data** - If the **Request** return a data
* **ACK** - If the **Request** is accepted
* **NACK** - If the **Request**  there is an error

![unav-frame-communication](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/unav-frame-comm.png)

## Example to send a Data
When the board receive a **Data** the board send back two type of frame message:

* **ACK** - If the **Request** is accepted
* **NACK** - If the **Request**  there is an error

![unav-frame-communication-data](https://github.com/officinerobotiche/or_bus_c.X/wiki/images/unav-frame-comm-2.png)