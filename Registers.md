<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
The processor registers maintain the state of the request handler being
executed.  The contents of each register is updated during the execution.

![Registers Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Registers%20Design.jpg)

### Interface
The interface to the registers component is made up of control signals, data
values and status flags.

#### Control
The registers component responds to the following control signals:
 * The `reset` signal sets the value in each register to zero.
 * The `PC++` signal increments the program counter `PC` by one.
 * The `load` signal tells the `Z` register to update its value with the
   `value in` data value.  It also loads in the new values of the status flags.
 * The three bit `Rz` signal determines which register is the `Z` register
   being updated.

#### Data
The registers component imports a 16 bit `Z` value and exports the values in all
eight 16 bit `values out` registers.

### Subcomponents
The registers component is made up of eight 16 bit registers.  The registers are
divided into two groups, a set of four system registers that maintain the state
of the processor, and a set of four general purpose registers that are used by
the request handler during processing.

#### Program Counter
The program counter `PC` contains the address of the next instruction to be
executed by the processor.

#### Instruction Register
The instruction register `IR` contains the current instruction being executed.

#### General Purpose Registers
The general purpose registers `R1` - `R5` are used by the system and handler
program to load constants and local variables that were calculated or retrieved
from memory (or the input buffer).

#### Status Register
The status register `ST` contains the eight user flags and eight system flags.
 * `Fn` {`ST[n]` the general purpose user flags `F1` - `F7` which are settable}
 * `FC` {`ST[8]` the resulting arithmetic/shift carry bit which is also settable}
 * `FV` {`ST[9]` an arithmetic overflow has occurred}
 * `FN` {`ST[10]` the result is negative}
 * `FZ` {`ST[11]` the result is zero}
 * `FH` {`ST[12]` the handler is being loaded into memory}
 * `FR` {`ST[13]` the request is being loaded into memory}
 * `FA` {`ST[14]` a memory address violation has occurred}
 * `FB` {`ST[15]` an I/O buffer error has occurred}
 * `FP` {`ST[16]` an abort request has occurred}

Only the `F1` - `FC` user flags are explicitly settable.  The system flags are
set implicitly by the processor during handler execution.

