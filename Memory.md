### Overview
The Memory Unit consists of 64K—16 bit memory registers.  The first eight memory
addresses refer to read-only memory (ROM) containing the boot instructions.  The
rest of the memory addresses are random access memory (RAM) which can be used to
contain the request handler code and any data it needs to handle the request and
generate an response.

![Memory Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Memory%20Design.jpg)

The last memory register (0xFFFF) is connected to an external input/output
buffer that is used to read or write one word (2 bytes) of data at a time
depending on the state of the processor and I/O buffer.

The I/O buffers are connected to the messaging service for a cloud provider to
handle inbound service requests.  When a new request is received, the buffer is
filled with the handler instructions for that type of request and the `handler`
signal is sent to the controller to set the `FB` flag.  Once the handler
instructions have been loaded into memory by the boot instructions, the
`handler` signal is turned off which clears the `FB` flag and the handler
instructions begin executing.

The buffer is then filled with the request data and the `request` signal is sent
to the controller to set the `FR` flag.  The handler reads in the request data
until the `request` signal is turned off which clears the `FR` flag.

The handler then processes the request data and outputs the response to the I/O
buffer.  Once the handler is done processing it resets the processor which
signals to the I/O buffer that the response is complete.
