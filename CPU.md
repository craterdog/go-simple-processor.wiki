<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
The "brain" of the processor is the central processing unit (CPU).  It retrieves
data and instructions from the memory unit, executes the instructions and writes
additional data to the memory unit.

![CPU Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/CPU%20Design.jpg)

### Central Processing Unit
The CPU performs a simple loop for executing a program stored in the memory unit:
```c
while notDone {
	PC = PC + 1      // Increment the program counter.
	IR = memory[PC]  // Fetch the next instruction from memory.
	execute(IR)      // Execute the instruction.
}
```

This loop is implemented in the controller which uses the status flags and data
values maintained in the registers to determine what to do for each instruction.
The controller delegates to the ALU any arithmetic or logical operations that
need to be done,

#### Controller
The controller determines what to do for each instruction retrieved from the
memory unit.

![Controller Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Controller%20Design.jpg)

#### Registers
The registers maintain the state of the system and program state.

![Registers Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Registers%20Design.jpg)

#### ALU
The arithmetic/logic unit (ALU) implements the arithmetic and logical operations
required by most of the instructions.

![ALU Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/ALU%20Design.jpg)
