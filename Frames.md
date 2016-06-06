Every single frame have this specific construction:
![ecosystem](images/unav-frame-2.png)

* **LNG** - Length of frame;
* **OPTION** - Type of frame (Request, ACK,NACK)
* **TYPE** - Which type of frame is sent;
* **COMMAND** - Command of frame message;
* **DATA** - Data of frame.

# Code

## Build a frame
CREATE_PACKET_DATA(cmd, type, data)

is the same function from: `createPacket((cmd), PACKET_DATA, (type), &(data), sizeof(data))`

## ACK and NACK frame
* CREATE_PACKET_ACK(cmd,type) 

  is the same function from: `CREATE_PACKET_RESPONSE(cmd, type, PACKET_ACK)`
* CREATE_PACKET_NACK(cmd,type)

  is the same function from: `CREATE_PACKET_RESPONSE(cmd, type, PACKET_NACK)`


CREATE_PACKET_RESPONSE(cmd, type, x) createPacket((cmd), (x), (type), NULL, 0)

 
