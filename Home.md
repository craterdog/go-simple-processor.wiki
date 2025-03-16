<img src="https://craterdog.com/images/CraterDog.png" width="30%">

## Go Simple Processor Simulator

### Overview
This project defines the design and instruction set for a simple 16 bit parallel
processor whose purpose is to handle the processing of one request from an
external source and resulting in one response back to the external source.

![Processor State Machine](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20State%20Machine.jpg)

It is ideal for the latest cloud-based web-service architectures like AWS Lambda
Functions or Azure Functions that execute a function for each web request that is
received.  These architectures don't require the overhead of an operating system
running on a traditional complex microprocessor.

![Processor Flow](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Flow.jpg)

### Architecture
This simple processor architecture is made up of several major components that
can be grouped as related to either central processing or memory management,
both using 16 bit words for data and memory addressing.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

The architecture diagram shows an example of the state of the processor while
processing a request.

#### Controller
The controller interprets each instruction and delegates the associated tasks
to the other parts of the processor as needed.

#### Registers
The current state of the processor is maintained in eight registers:
 * `R1` - `R4` are general purpose registers for storing the addresses and
   values used during the handling of a request.
 * `PC` - `ST` are system registers and are not generally accessible by the
   handler code.

#### ALU
The controller delegates most mathematical operations to the arithmetic/logic
unit (ALU):
 * Unary Operations
 * Binary Operations
 * Boolean Operations
 * Logical Operations

#### Memory
The processor memory is made up of 64K of addressable words {`0x0000` -
`0xFFFF`} where one word is 16 bits.

The first address `0x0000` in memory is mapped to the external I/O buffer.  It
is used to input the handler code, the request input, and return the generated
result output.  This address can be read from or written to depending on the
current state of the system status flags in the `ST` register.

Addresses `0x0001 - 0x0007` contain the read-only bootstrap code.  Notice that
the actual bootstrap code is only seven instructions long because the design of
the processor is so simple.  The remaining addresses are random access memory
(RAM).

The process flow diagram above includes a check for an instruction fault.  When
this occurs a memory dump of the entire processor state is generated.  Since the
I/O mapped address and the read-only bootstrap code are meaningless they are
replaced in the memory dump by the values in the eight registers as follows:
 * `0x0000` - `0x0007` contain the values currently stored in `R1` - `ST`
 * `0x0008` - `0xFFFF` contain the current contents of the entire RAM.

Therefore the resulting 64K word dump may be used to completely reproduce the
state of the processor when the instruction fault occurred.

### Instruction Set
The instruction set for this processor is made up of four types of instructions.

#### Processor Control Instructions
A processor control instruction determines where the next instruction to be
executed is located in memory.

#### Status Flag Instructions
The status flag instructions allow a request handler to modify the state of the
user status flags: `F1` - `F7` and the carry flag `FC` which is used for both
arithmetic operations and bit shifting operations.

The current value of any user or system status flag may be used to determine
whether or not the next instruction in memory will be executed—or if the
location of the next instruction is some positive or negative offset from the
current instruction in memory.

#### Arithmetic/Logic Instructions
The arithmetic and logic instructions utilize the ALU to perform operations that
may involve the values in registers and stores the result of each operation in a
register.

#### Memory Access Instructions
The memory access instructions are used to read data from, and write data to,
specific memory locations.  They are also used to read in a web request and
write out the generated response.

### Getting Started
To include the Go packages for this module use the following import statement:
```go
import (
	pro "github.com/craterdog/go-simple-processor/v2"
)
```

To view detailed information about any part of this processor architecture click
on the links listed in the side bar in the upper right corner [↗️](Home) of this
page.
