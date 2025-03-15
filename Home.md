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
This simple processor architecture is made up of two major components—the
Central Processing Unit (CPU) and the Memory Unit, both using 16 bit words and
memory addressing.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

#### Memory
 * 64K of addressable words {`0x0000` - `0xFFFF`}
 * 1 word = 16 bits
 * Address `0x0000` is for I/O {readable and writable}
 * Addresses `0x0001` - `0x0007` are the persistent, read-only boot instructions
 * Addresses `0x0008` - `0xFFFF` are random access memory (RAM)

### Instruction Set
The instruction set for this processor is made up of four types of instructions.

#### Processor Control Instructions
A processor control instruction determines where the next instruction to be
executed is located in memory.

#### Status Flag Instructions
The status flag instructions allow a program to modify the state of the user
status flags: `F1` - `F7` and the carry flag `FC` which is used for both
arithmetic operations and bit shifting operations.

The current value of any status flag may be used to determine whether or not
the next instruction in memory will be executed, or if the location of the next
is some positive or negative offset from the current instruction in memory.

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
