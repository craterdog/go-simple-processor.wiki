[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

## Go Simple Processor Simulator

### Overview
This project defines the design and instruction set for a simple 16 bit message
processor whose purpose is to handle the processing of a single request from an
external source and return a single response back to that external source.

![Cloud Service](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Cloud%20Service.jpg)

It is ideal for the latest cloud-based web-service architectures like AWS Lambda
Functions or Azure Functions that execute a function for each web request that is
received.  These architectures don't require the overhead of an operating system
running on a traditional complex microprocessor.

Such a simple processor does not need to worry about handling interrupts and has
only four states as the following state machine shows.

![Processor State Machine](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20State%20Machine.jpg)

Each state can be represented using two bits that represent when reading and
writing are occuring with the I/O buffer.  A typical process flow is something
like the following.

![Processor Flow](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Flow.jpg)

Notice that regardless of whether or not an error occurs during the handling of
the message a response is generated.  The error response is a complete dump of
the processor state at the time of the error including the registers and all of
the RAM for a total of 64K words.  The resulting 64K word dump may be used to
completely reproduce the state of the processor when the execution fault
occurred.

### Architecture
This simple processor architecture is made up of several major components that
can be grouped as related to either central processing or memory management,
both using 16 bit words for data and memory addressing.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

The architecture diagram shows an example of the state of the processor while
processing a request.  Notice that due to the simplicity of this processor
architecture the instructions in the Boot ROM are only eight words long.  This
means that the contents of the eight registers at the time of an error can be
recorded in the first eight words of the memory dump.

#### Controller
The controller fetches the next instruction to be executed, interprets it and
delegates specific tasks to the other parts of the processor as needed.

#### Registers
The current state of the processor is captured in eight registers:
 * `ST` is the status register that holds system and user flags.
 * `R1` - `R5` are general purpose registers for storing the addresses and
   values used during the handling of a request.
 * `IR` is the register that contains the current instruction being executed.
 * `PC` is the program counter that points to the next instruction in memory.

#### ALU
The controller delegates most mathematical operations to the arithmetic/logic
unit (ALU):
 * unary operations
 * binary operations
 * boolean operations
 * bitwise logical operations

#### Memory
The processor memory is made up of 64K of addressable words {`0x0000` -
`0xFFFF`} where one word is 16 bits.

Addresses `0x0000 - 0x0007` contain the read-only bootstrap instructions.
Notice that the actual bootstrap instructions are only eight words long because
the design of the processor is so simple.  The remaining addresses are random
access memory (RAM).

The last address in RAM `0xFFFF` is mapped to an external I/O buffer.  It is
used to input the handler instructions, the request data, and output the
generated result data.  This address can be read from or written to depending on
the current state of the system status flags in the `ST` register.

### Instruction Set
The instruction set for this processor is made up of four types of instructions.

![Instruction Format](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Instruction%20Format.jpg)

#### Unconditional Jump Instructions
Jump instructions add a positive or negative offset to the current value in the
program counter `PC`.  An offset of zero is considered a `NOP` instruction
which simply leaves the program counter pointing to the next instruction in
memory.

#### Qualified Branch Instructions
Conditional branch instructions use the value of a status flag to determine
whether or not to add a positive or negative offset to the current value in the
program counter `PC`.

Alternatively, the _user_ status flags may be set or cleared and an optional
offset specified that is unconditionally added to the program counter.  The
_system_ status flags can only be modified indirectly as the result other
instructions.

#### Arithmetic/Logic Instructions
The arithmetic and logic instructions utilize the ALU to perform operations that
may involve the values in registers and stores the result of each operation in a
register.

#### Memory Access Instructions
The memory instructions are used to read data from, and write data to, specific
memory locations.  They are also used to read in a web request and write out the
generated response.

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
