<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
The processor registers maintain the state of the request handler being
executed.  The contents of each register is updated during the execution.

![Registers Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Registers%20Design.jpg)

### Registers
The registers are divided into two groups, a set of general purpose registers
that are used by the handler and a set of system registers that maintain the
state of the processor.

#### General Purpose
 * `Rn` {general purpose registers: `R1` - `R4`}
 * `PC` {program counter containing the address of the current instruction}

#### System State
 * `IR` {instruction register containing the instruction being executed}
 * `DA` {address register containing the first address of data memory}
 * `ST` {status register containing nine system flags and seven user flags}

### Flags
The status register `ST` contains a set of user settable boolean flags and a
set of flags that represent the current system status.

#### User Settable
 * `Fn` {general purpose user flags: `F1` - `F7` which are settable}
 * `FC` {carry flag which is settable}

#### System Status
 * `FV` {overflow flag}
 * `FN` {negative result flag}
 * `FZ` {zero result flag}
 * `FB` {boot mode flag}
 * `FD` {data mode flag}
 * `FI` {I/O error flag}
 * `FA` {address error flag}
 * `FP` {permission error flag}

