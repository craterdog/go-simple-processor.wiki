### Overview
The Memory Unit consists of 64K—16 bit memory registers.  The first register
(0x0000) is actually connected to an external input/output buffer that is used
to read or write one word (2 bytes) of data respectively depending on the
operation.

![Memory Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Memory%20Design.jpg)

The first register (at address 0x0000) is actually connected to external input
and output buffers that are used to read one word from the input buffer, or
write one word to the output buffer depending on the operation.  The buffers
are connected to the messaging service for a cloud provider to handle inbound
service requests.

The Memory Unit can signal the Central Processing Unit when input is available
in the input buffer, and/or output to the output buffer is allowed.

The Memory Unit has two other types of random access storage:
 * A small set of persistent, read-only storage registers that maintain the
   instructions needed to "bootstrap" a program into memory to be run.
 * A large set of transient, read-write storage registers that hold the
   instructions and data associated with the running program.

To view the details of the Central Processing Unit, or the Memory Unit, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.

#### Memory Control Lines
The Memory Unit is controlled by the four control lines (W, R, O, and I).
The first two tell the memory unit when to read from or write to memory.

|        Memory       |  R  |  W  |
|---------------------|-----|-----|
| do nothing          |  0  |  0  |
| write to memory     |  0  |  1  |
| read from memory    |  1  |  0  |
| reset memory to 0's |  1  |  1  |

If both the R and W lines are set to one, the memory unit resets RAM to all
zeros.

The second two control lines tell the memory unit to clear the input buffer,
the output buffer, or both buffers.

|     I/O Buffers     |  I  |  O  |
|---------------------|-----|-----|
| do nothing          |  0  |  0  |
| clear output buffer |  0  |  1  |
| clear input buffer  |  1  |  0  |
| clear both buffers  |  1  |  1  |

Setting all four control lines to one resets the entire memory unit so that it
is ready to load a new program for execution.

#### CPU Control Lines
The CPU can be told when input and/or output buffers are ready to process data
requests via two control lines (O and I) which may be set by the Memory Unit as
follows:

|      I/O Ready      |  I  |  O  |
|---------------------|-----|-----|
| neither is ready    |  0  |  0  |
| output is allowed   |  0  |  1  |
| input available     |  1  |  0  |
| both are ready      |  1  |  1  |

When input data is available, or the output data buffer has room for more data,
the control line for that buffer is set to one to indicate to the CPU that it
can be used.  Once the CPU has read all of the available data from the input
buffer, or filled the output buffer with data, the control line for that buffer
is set back to zero indicating that it is no longer ready.

#### Boot ROM
The first six memory registers (0x0000-0x0005) are read-only and contain the
instructions for loading in the actual program to be executed.
```
R1 := 0x0000     ! The address of the I/O buffer.
R2 := 0x0007     ! First available address in RAM.
R3 <- @(R1)      ! Load an instruction from the input buffer.
R3 -> @(R2)      ! Write the instruction to RAM.
R2 := R2 + 1     ! Increment the address into RAM.
JUMP BY -3 ON I  ! Repeat this if more input is available.
```
Notice that once the input available flag (I) is no longer true the next
instruction executed is at address `0x0007` which is the first instruction that
was loaded during the boot process.  From then on the loaded program is
executing.

