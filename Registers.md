<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
The processor registers maintain the state of the request handler being
executed.  The contents of each register is updated during the execution.

![Registers Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Registers%20Design.jpg)

### Registers
The registers are divided into two groups, a set of system registers that
maintain the state of the processor, and a set of general purpose registers
that are used by the request handler during processing.

#### System State
 * `PC` {program counter containing the address of the next instruction}
 * `IR` {instruction register containing the instruction being executed}
 * `DA` {address register containing the first address of data memory}
 * `ST` {status register containing the system flags and user flags}

#### General Purpose
 * `Rn` {general purpose registers: `R1` - `R4`}

### Flags
The status register `ST` contains a set of user settable boolean flags and a
set of flags that represent the current system status.

#### User Settable
 * `Fn` {`ST[n]` the general purpose user flags `F1` - `F7` which are settable}
 * `FC` {`ST[8]` the resulting arithmetic/shift carry bit which is also settable}

#### System Status
 * `FV` {`ST[9]` an arithmetic overflow has occurred}
 * `FN` {`ST[10]` the result is negative}
 * `FZ` {`ST[11]` the result is zero}
 * `FH` {`ST[12]` the handler is being loaded into memory}
 * `FR` {`ST[13]` the request is being loaded into memory}
 * `FB` {`ST[14]` an I/O buffer error has occurred}
 * `FA` {`ST[15]` a memory address error has occurred}
 * `FP` {`ST[16]` a permission error has occurred}

