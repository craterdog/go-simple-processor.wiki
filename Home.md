### Overview
This simple processor architecture is made up of two major components—the
Central Processing Unit (CPU) and the Memory Unit.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

### Central Processing Unit
The Central Processing Unit (CPU) is made up of several subcomponents:
 * A controller that coordinates the running of a program.
 * A set of general purpose registers that are used to hold local variables.
 * An arithmetic/logic unit (ALU) the performs various operations on the registers.

The CPU reads instructions and data from the Memory Unit.  It then executes the
instructions and write the resulting data back to the Memory Unit.  At a very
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

