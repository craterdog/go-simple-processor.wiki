### Overview
The Memory Unit consists of 64K—16 bit memory registers.  The first eight memory
addresses refer to read-only memory (ROM) containing the boot instructions.  The
rest of the memory addresses are random access memory (RAM) which can be used to
contain the request handler code and any data it needs to handle the request and
generate an response.

The last memory register (0xFFFF) is connected to an external input/output
buffer that is used to read or write one word (2 bytes) of data depending on the
state of the processor and I/O buffer.

The I/O buffers are connected to the messaging service for a cloud provider to
handle inbound service requests.

![Memory Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Memory%20Design.jpg)

