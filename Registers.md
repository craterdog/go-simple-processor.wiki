[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
The processor registers maintain the state of the request handler being
executed.  The contents of each register is updated during the execution.

![Registers Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Registers%20Design.jpg)

### Interface
The interface to the registers component is made up of control signals, data
values and status flags.

#### Control
The registers component responds to the following control signals:
 * The `abort` signal tells the processor to stop handling the current message
   and generate a register/memory dump as the output.
 * The `reset` signal sets the value in each register to zero.
 * The `PC++` signal increments the program counter `PC` by one.
 * The `set flag` signal sets the flag associated with `Fn` to `1`.
 * The `clear flag` signal sets the flag associated with `Fn` to `0`.
 * The three bit `Fn` signal determines which flag is being set.
 * The `ALU` signal determines whether or not the current instruction use the ALU.
 * The `load` signal tells the `Z` register to update its value with the
   `value in` data value.  It also loads in the new values of the status flags.
 * The three bit `Rz` signal determines which register is the `Z` register
   being updated.

#### Data
The registers component imports a 16 bit `Z` value to be loaded into a register
and exports the current values in all eight 16 bit `registers`.

#### Flags
The registers component understands the following flags:
 * The `carry in` flag contains the current value of the `FC` flag and is passed
   to the ALU.
 * The `carry out` flag contains the resulting value of the `FC` flag after the
   ALU function has been performed.
 * The `overflow` flag is set if the ALU function resulted in an arithmetic
   overflow.
 * The `abort` flag is set by the external environment when a message handler
   has been running too long.  It causes a dump of the processor state to be
   generated.
 * The `buffer error` flag is set when there is a problem with the external I/O
   buffer.
 * The two `buffer state` flags specify the current state of the I/O buffer
   (i.e. `processing`, `reading`, `writing` or `dumping`).

### Subcomponents
The registers component is made up of eight 16 bit registers.  The registers are
divided into two groups, a set of three system registers that maintain the state
of the processor, and a set of five general purpose registers that are used by
the request handler during processing.

#### Status Register
The status register `ST` contains the current state of the eight user flags and
eight system flags.

![Flags Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Flags%20Design.jpg)

The flags are used by the `BRANCH` instructions to determine whether or not to
adjust the program counter `PC` by a specified offset.

*User Flags*

The user flags can be set or cleared explicitly by specific instruction types:
 * `FC` the resulting arithmetic/shift carry bit which is also settable
 * `Fn` the general purpose user flags `F1` - `F7` which are settable

*System Flags*

The system flags are set and cleared implicitly during the execution of most
processor instructions:
 * `FV` an arithmetic overflow has occurred
 * `FN` the result is negative
 * `FZ` the result is zero
 * `FR` the I/O buffer has input available to be read
 * `FW` the I/O buffer is ready to receive output
 * `FA` an abort signal was received
 * `FM` a memory access violation has occurred
 * `FB` an I/O buffer error has occurred

#### General Purpose Registers
The general purpose registers `R1` - `R5` are used by the system and handler
program to load constants and local variables that were calculated or retrieved
from memory (or the input buffer).

#### Instruction Register
The instruction register `IR` contains the current instruction being executed.

#### Program Counter
The program counter `PC` contains the address of the next instruction to be
executed by the processor.

#### Flag Encoder
The status flag encoder is responsible for merging updated status flag values with
the current status flag values from the status register `ST` and passing the
updated values back to the status register.

![Encoder Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Encoder%20Design.jpg)
