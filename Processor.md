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

#### Controller
The controller decodes each instruction and delegates different parts of the
instruction to different subcomponents.

#### ALU
The arithmetic/logic unit (ALU) takes two inputs `A` and `B` and executes a
specific function on them resulting in an output `C` and some status flags
representing information about the result.

#### Registers
The registers consist of a program counter `PC` which is incremented each time
it is read, and seven additional registers that maintain the current state of
the processor.  For any given instruction, two output registers `X` and `Y` can
be selected and one input register `Z` can be loaded with the result of an
instruction.

#### Memory
The main memory allows the value at a specific memory address to be read or
updated.  There are 64K words maintained by the main memory.  Only the random
access memory (RAM) values in the address range `0x0008` to `0xFFFF` may be
written to.  Addresses in the range `0x0000` to `0x0007` contain the boot
instructions in read-only memory (ROM).
