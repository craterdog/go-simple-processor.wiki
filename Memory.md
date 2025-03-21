### Overview
The memory component consists of 64K—16 bit memory registers.  The first eight
memory addresses refer to read-only memory (ROM) that maintains the boot
instructions.  The rest of the memory addresses are associated with random
access memory (RAM) which maintain the request handler instructions and any data
it needs to handle the request and generate a response.

![Memory Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Memory%20Design.jpg)

### Interface
The interface to the memory component is made up of control signals, data
values and status flags.

#### Control
The memory component responds to the following control signals:
 * The `reset` signal sets the data value in each memory location to zero.
 * The `read` signal tells a memory location to return its value as the
   `value out` data value.
 * The `write` signal tells a memory location to update its value with the
   `value in` data value.
 * The 16 bit `address` signal determines which memory location is being
   accessed.

#### Data
The memory component imports a 16 bit `value in` data value and exports a 16 bit
`value out` data value.

#### Flags
The memory component sets the following status flags based on the state of the
I/O buffer:
 * The `handler` flag is set while the handler instructions are being loaded
   into memory.
 * The `request` flag is set while the request data is being loaded into memory.
 * The `error` flag is set when an I/O buffer error has occurred.

### Subcomponents
The memory component is made up of three types of memory.

#### Boot ROM
The first eight memory locations (`0x0000` - `0x0007`) within the memory
component contain the read-only boot instructions (Boot ROM) which load the
handler instructions into RAM prior to executing the request handler.

#### RAM
Most of the memory locations (`0x0008` - `0xFFFE`) within the memory component
provide random access memory (RAM).  These locations can be read from and
written to by the system boot instructions and request handler instructions.

#### Memory Mapped I/O
The last memory location (`0xFFFF`) is connected to an external input/output
(I/O) buffer that is used to transmit the handler instructions and data to the
processor and return the generated response.  The I/O buffers are connected to
the messaging service for a cloud provider to handle inbound service requests.

The processor reads or writes one word (2 bytes of data) at a time depending on
the state of the processor and I/O buffer as follows:
 * When the `handler` flag is set the handler instructions can be read from
   `0xFFFF` using the `read` signal.
 * When the `request` flag is set the request data can be read from `0xFFFF`
   using the `read` signal.
 * When neither flag is set the response data can be written to `0xFFFF` using
   the `write` signal.
 * When the `reset` signal is received the I/O buffer flushes the output data
   and is ready to handle a new request.

If any errors are encountered while using the I/O buffer the `error` flag is
set and the processor generates a 64K register/memory dump as the response data.
