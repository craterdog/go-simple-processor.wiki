[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The controller decodes each instruction and delegates different parts of the
instruction to the ALU, registers and memory.

![Controller Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Controller%20Design.jpg)

### Interface
The interface to the controller is made up of control signals and data values.

#### Control
The controller tells the ALU what function to execute on its data values.  It
tells the registers when to increment the program counter `PC`, when to load a
new data value into one of the registers, and when to set and clear flags.  The
controller also reads data from and writes data to memory addresses in memory.
And finally, the controller can reset both the registers and memory to their
initial values (all `0x0000`).

#### Data
The controller passes two data values to the ALU and receives back the resulting
value.  It receives the current values of each register and passes in a new
value to be stored in one of the registers.
The controller also passes into memory a data value to be written and receives
any data values read from memory.

### Subcomponents
The controller has a single subcomponent.

#### Instruction Decoder
The instruction decoder interprets the bits that make up the current instruction
in the instruction register `IR` and sets the corresponding signals and data
offset values.

![Decoder Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Decoder%20Design.jpg)

