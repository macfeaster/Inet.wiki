The ATM server and clients communicate over TCP sockets.
All data packets are exactly 10 bytes, with two exceptions:
* When the client sends the boot command packet, the response is a null-terminated JSON string, which contains all necessary data for the client to operate. This includes the request and response commands available and available language packs.
* When the client receives a command packet with command ID 70 (broadcast), it should expect a null-terminated JSON string, which contains new welcome/start menu messages for all available languages.

## Data packet structure

    +-------+-------+-------+-------+-------+-------+-------+-------+-------+-------+
    |  Cmd  |                               Data                    | Code  |   ID  |
    | 1 byte|                             7 bytes                   |1 byte | 1 byte|
    +-------+-------+-------+-------+-------+-------+-------+-------+-------+-------+

### Explanation:

	CMD:
		1 byte, representing the command ID (0-255)
	Data:
		Signed integer 64-bit, where the 8 most significant bits are discarded
	#ID#:
		1 byte, representing the machine/ATM ID currently in use. The software update
		received by sending the boot command contains this ID.
	#CODE#:
		Code for using elevated commands, one-time use. This is supplied separately
		to the user. 1 byte.

