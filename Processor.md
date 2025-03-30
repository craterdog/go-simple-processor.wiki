### Overview
The design of this simple processor is made up of four components and the
interfaces between them.

![Processor Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Design.jpg)

The processor reads instructions and data from the main memory, executes the
instructions and writes the resulting data back to the main memory.  At a very
high-level the pseudocode for this process is as follows:
```c
while notDone {
	IR = memory[PC++]  // Fetch the next instruction from memory.
	execute(IR)        // Execute the instruction.
}
```

### Interface
The processor is self-contained so the interface to the processor is very simple
and consists of only two interactions:
 * an external I/O buffer that interfaces between the memory component and
   requests received by a web service.
 * an `abort` signal that is used to terminate a request handler that has been
   running too long.

#### Control
The `abort` signal tells the processor to dump the state of its processors and
memory as its response and reset its state so that it is ready to handle a new
request.  This means that the registers and memory (RAM) are set to zero and the
I/O buffer is cleared.  In general, the `abort` signal is only sent when a
processor is locked in an infinite loop.  Otherwise, each processor will reset
itself automatically each time it has completed the handling of a request and
returned a response.

#### Data
There is an I/O bus that connects the processor to a data buffer associated with
the request to be handled.  It interacts directly with the memory mapped I/O
register at address `0xFFFF` in RAM.  The memory mapped I/O architecture makes
the processor design independent of any protocols used by the I/O bus.

### Subcomponents
The processor design consists of four subcomponents with simple interfaces
connecting them.  All dependencies involve the controller which coordinates all
interactions between the subcomponents.

#### Controller
The controller decodes each instruction and delegates different parts of the
instruction to the other subcomponents.

#### ALU
The arithmetic/logic unit (ALU) takes two inputs value `A` and `B` plus a
`carry in` flag and executes a specific function on them resulting in an output
value `C` plus the resulting `carry out` and `overflow` flags.

#### Registers
The registers consist of a program counter `PC` which can be incremented, and
seven additional registers that maintain the current state of the processor
including the status flags.

#### Memory
The main memory allows the value at a specific memory address to be read or
updated.  There are 64K words maintained by the main memory.  Only the random
access memory (RAM) values in the address range `0x0008` to `0xFFFF` may be
written to.  Addresses in the range `0x0000` to `0x0007` contain the boot
instructions in read-only memory (ROM).
