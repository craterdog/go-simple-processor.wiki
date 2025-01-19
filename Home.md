### Overview
This simple processor architecture is made up of two major components—the
central processing unit (CPU) and the memory unit.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

### Central Processing Unit
The central processing unit (CPU) is made up of several subcomponents:
 * A controller that coordinates the running of a program.
 * A set of general purpose registers that are used to hold local variables.
 * An arithmetic/logic unit (ALU) the performs various operations on the registers.

The CPU reads instructions and data from the memory unit.  It then executes the
instructions and write the resulting data back to the memory unit.  At a very
high-level the pseudocode for this process is as follows:
```go
while notDone {
    instruction = readData(counter++)  // Fetch the next instruction from memory.
    execute(instruction)               // Execute the instruction.
}
```

### Memory Unit
The Memory Unit consists of 64K random access storage registers—each containing
1 word (16 bits) of information.

The first register (at address 0x0000) is actually connected to an external
input/output buffer that is used to read one word from the input buffer, or
write one word to the output buffer depending on the operation.

The memory unit can signal the central processing unit when input is available
in the input buffer, and/or output to the output buffer is allowed.

The memory unit has two other types of random access storage:
 * A small set of persistent, read-only storage registers that maintain the
   instructions needed to "bootstrap" a program into memory to be run.
 * A large set of transient, read-write storage registers that hold the
   instructions and data associated with the running program.

To view the details of the central processing unit, or the memory unit, click on
links listed in the side bar in the upper right corner [↗️](Home) of this page.

