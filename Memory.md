### Overview
This simple processor architecture is made up of two major components—the
central processing unit (CPU) and the memory unit.

![Architecture Model](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Processor%20Architecture.jpg)

### Central Processing Unit
The central processing unit reads instructions and data from the memory unit,
executes the instructions and write the resulting data back to the memory unit.

#### Controller
The controller interprets each instruction and delegates different parts of the
instruction to different subcomponents.

The controller maintains a set of boolean flags that capture the state of the
processing:
 * `N` - The negative flag is set when the most significant bit of the result
   is one.
 * `Z` - zero flag is set when the result is zero.
 * `C` - The carry flag is set when an ALU operation results in (or requires) an
   extra bit.
 * `V` - The overflow flag is set when the result of a signed operation
   overflows (or underflows) the possible values for the result.
 * `U` - The user flag can be used to efficiently manage a boolean variable in a
   program.
 * `I` - The input available flag is set to one when the memory unit's input
   buffer contains unread data.
 * `O` - The output allowed flag is set to one when the memory unit's output
   buffer is not yet full.
 * `S` - The stop flag is set to one when the processor is not running.

To help facilitate the processing the controller maintains a set of specialized
registers:
 * `AR` - The address register holds a memory address that is used by the memory
   unit to read data from or write data to the address in memory.
 * `DR` - The data register contains a single word of data that is to be written
   to memory or was retrieved from memory.
 * `PC` - The program counter contains the address in memory of the next
   instruction to be processed.
 * `IR` - The instruction register contains the current instruction being
   processed by the central processing unit.

The controller is basically in an endless loop running the following pseudocode:
```go
func run() {
    while isRunning() {
        IR = readData(PC++)  // Fetch the next instruction from memory.
        execute(IR)          // Execute the instruction.
    }
}

func isRunning() bool {
    flagNotSet = (FL & 0x01) == 0x00  // Whether or not the S flag is set.
	validPC = PC > 0x0006             // Whether or not the PC is valid.
	return flagNotSet && validPC      // Both must be true.
}

func readData(address) data {
    AR = address  // Load the address into the address register.
    DR = M[AR]    // Retrieve the data at that address into the data register.
    return DR     // Return the read data.
}
```

#### Registers
In addition to the specialized registers, there are eight general purpose
registers which programs can use to hold the values of variables.  Instructions
involving registers are much faster than instructions that require memory access.

#### Arithmetic/Logic Unit
For instructions that require the manipulation of data in the general purpose
registers the controller delegates these operations to the arithmetic/logic unit
(ALU) which has the following subcomponents:
 * Assignment Unit - This unit handles the assignment of constants and register
   values to a specified register.
 * Logical Unit - This unit handles the logical operations between the values in
   two registers and places the result in a third register.
 * Relational Unit - This unit handles the relational operations between the
   values in two registers and places the result in a third register.
 * Arithmetic Unit - This unit handles the shifting of a value in a register, or
   arithmetic operations between the values in two registers and places the
   result in another register.

### Memory Unit
The Memory Unit consists of 64K random access storage registers—each containing
1 word (16 bits) of information.

The Memory Unit consists of 64K—16 bit memory registers.  The first register
(0x0000) is actually connected to an external input/output buffer that is used
to read or write one word (2 bytes) of data respectively depending on the
operation.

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

#### Memory Control Lines
The Memory Unit is controlled by the four control lines (W, R, O, and I).
The first two tell the memory unit when to read from or write to memory.

|        Memory       |  R  |  W  |
|---------------------|-----|-----|
| do nothing          |  0  |  0  |
| write to memory     |  0  |  1  |
| read from memory    |  1  |  0  |
| reset memory to 0's |  1  |  1  |

If both the R and W lines are set to one, the memory unit resets RAM to all
zeros.

The second two control lines tell the memory unit to clear the input buffer,
the output buffer, or both buffers.

|     I/O Buffers     |  I  |  O  |
|---------------------|-----|-----|
| do nothing          |  0  |  0  |
| clear output buffer |  0  |  1  |
| clear input buffer  |  1  |  0  |
| clear both buffers  |  1  |  1  |

Setting all four control lines to one resets the entire memory unit so that it
is ready to load a new program for execution.

#### CPU Control Lines
The CPU can be told when input and/or output buffers are ready to process data
requests via two control lines (O and I) which may be set by the Memory Unit as
follows:

|      I/O Ready      |  I  |  O  |
|---------------------|-----|-----|
| neither is ready    |  0  |  0  |
| output is allowed   |  0  |  1  |
| input available     |  1  |  0  |
| both are ready      |  1  |  1  |

When input data is available, or the output data buffer has room for more data,
the control line for that buffer is set to one to indicate to the CPU that it
can be used.  Once the CPU has read all of the available data from the input
buffer, or filled the output buffer with data, the control line for that buffer
is set back to zero indicating that it is no longer ready.

#### Boot ROM
The first six memory registers (0x0000-0x0005) are read-only and contain the
instructions for loading in the actual program to be executed.
```
R1 := 0x0000     ! The address of the I/O buffer.
R2 := 0x0007     ! First available address in RAM.
R3 <- @(R1)      ! Load an instruction from the input buffer.
R3 -> @(R2)      ! Write the instruction to RAM.
R2 := R2 + 1     ! Increment the address into RAM.
JUMP BY -3 ON I  ! Repeat this if more input is available.
```
Notice that once the input available flag (I) is no longer true the next
instruction executed is at address `0x0007` which is the first instruction that
was loaded during the boot process.  From then on the loaded program is
executing.

### Program Control
The flow of control for a program is determined by the program counter (PC) and
the instructions loaded into the instruction register (IR) and accumulator (AC)
from memory.
```
run() {
    reset()
    boot()
    set(R)
    while R {
        step()
    }
}

reset() {
    memory(reset)
    AR = 0x0000
    PC = 0x0000
    DR = 0x0000
    IR = 0x0000
    FLAGS = 0x00
    for index = 1 to 8 {
        R[index] = 0x0000
    }
}

boot() {
    PC = 0x000F
    while I {
        AR = 0xFFFF
        memory(read)
        AR = PC
        PC++
        memory(write)
    }
    PC = 0x000F
}

step() {
    AR = PC
    PC++         # Increment the program counter.
    DR = M[AR]   # Fetch the next instruction from memory.
    IR = DR      # Fetch the next instruction from memory.
    execute(IR)  # Execute the instruction.
} while PC > 0   # Until the program counter goes back to zero.
```
Each memory address refers to a word (16 bits) rather than a byte (8 bits).
`[00][*][*************]`

### Instruction Format
An instruction is either one or two words long, each word being 16 bits.  The
first word is the actual instruction and the second word is an *optional* data
value.  The instructions are grouped by type:
 * Branch Operations
 * Signal Operations
 * Assignment Operations
 * Logical Operations
 * Relational Operations
 * Arithmetic Operations
 * Memory Access

#### Skip Instruction
Skip the current instruction {offset = 0}.
`[00][0][0000000000000]`

```
SKIP {
    # Do nothing.
}
```

#### Jump by Offset
Jump by offset {-4095..4095} unconditionally.
`[00][0][soooooooooooo]`

```
JUMP BY offset {
    AC = IR[5:16]         # Extract the offset from the instruction.
    if IR[4] {
        AC = 0xF000 | AC  # Extend the sign of a negative offset.
    }
    AC = PC + AC          # Add the offset to current the program counter.
    PC = AC               # Update the program counter.
}
```

#### Halt
Halt unconditionally.
`[00][0][1000000000000]`

```
HALT {
    PC = 0  # Reset the program counter.
}
```

#### Jump by Offset on a Flag Value
Jump by an offset in the range [-511..511] if the specified flag is true.
`[00][1][fff][sooooooooo]`

```
JUMP BY offset ON flag {
    if F[IR[4:6] + 1] {
        AC = IR[8:16]         # Extract the offset from the instruction.
        if IR[7] {
            AC = 0xFE00 | AC  # The sign of the offset must be negative.
        }
        AC = PC + AC          # Add the offset to current the program counter.
        PC = AC               # Update the program counter.
    }
}
```

#### Halt on a Flag Value
Halt if the specified flag is true.
`[00][1][fff][1000000000]`

```
HALT ON flag {
    if F[IR[4:6] + 1] {
        PC = 0  # Reset the program counter.
    }
}
```

### Assignment Operations
`[01][00][***][***][***][***]`

#### Clear the Carry Flag
Set the carry flag to false.
`[01][00][000][000][000][000]`
```
C := FALSE {
    F[C] = false  # Set the carry flag to false.
}
```

#### Set the Carry Flag
Set the carry flag to true.
`[01][00][000][000][000][001]`
```
C := TRUE {
    F[C] = true  # Set the carry flag to true.
}
```

#### Assignment of False
Copy the boolean value false into Ri.
`[01][00][001][iii][000][000]`

```
Ri := FALSE {
    AC = 0     # Assign the value of false to the accumulator.
    R[i] = AC  # Assign the value in the accumulator to the register.
}
```

#### Assignment of True
Copy the boolean value true into Ri.
`[01][00][001][iii][111][111]`

```
Ri := TRUE {
    AC = -1    # Assign the value of true to the accumulator.
    R[i] = AC  # Assign the value in the accumulator to the register.
}
```

#### Assignment of an Offset Value
Copy the offset value with sign extension into Ri.  The offset must be in the
range [-31..31].

`[01][00][001][iii][soo][ooo]`

```
Ri := offset {
    AC = IR[12:16]        # Extract the offset from the instruction.
    if IR[11] = true {
        AC = 0xFFE0 | AC  # Extend the sign of a negative offset.
    }
    R[i] = AC             # Assign the offset to the register.
}
```

#### Assignment of a Random Value
Copy a random value into Ri.
`[01][00][001][iii][100][000]`

```
Ri := RANDOM {
    AC = random()  # Generate a new random number.
    R[i] = AC      # Assign the random number to the register.
}
```

#### Assignment of a Constant Value
Copy a constant value into Ri.
`[01][00][010][iii][000][000] [cccccccccccccccc]`

```
Ri := constant {
    AC = M[PC]   # Fetch the constant value from memory.
    PC = PC + 1  # Increment the program counter.
    R[i] = AC    # Assign the constant value to the register.
}
```

#### Assignment of the value from a register.
Copy the value in the j-register into the i-register.
`[01][00][011][iii][jjj][000]`

```
Ri := Rj {
    AC = R[j]  # Retrieve the value from the source register.
    R[i] = AC  # Assign the value to the destination register.
}
```

### Boolean Operations
`[01][01][***][***][***][***]`

Copy the logical inverse of the value in the j-register into the i-register.
`[01][11][010][iii][jjj][000]`
*Note that the IR[5:7] value matches the arithmetic operations rather than the
boolean operations.*

```
Ri := NOT Rj {
    AC = R[j]  # Retrieve the value from the source register.
    AC = !AC   # Calculate the logical inverse of this value.
    R[i] = AC  # Assign the result to the destination register.
}
```

Copy the logical conjunction of the value in the j-register with the value in the k-register into the i-register.
`[01][01][000][iii][jjj][kkk]`

```
Ri := Rj AND Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC & R[k]  # AND this value with the value from the second register.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical non-implication of the value in the j-register with the value in the k-register into the i-register.
`[01][01][001][iii][jjj][kkk]`

```
Ri := Rj SAN Rk {
    AC = R[k]       # Retrieve the value from the second register.
    AC = !AC        # Calculate the logical inverse of this value.
    AC = AC & R[j]  # AND this value with the value from the first register.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical disjunction of the value in the j-register with the value in the k-register into the i-register.
`[01][01][010][iii][jjj][kkk]`

```
Ri := Rj OR Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC | R[k]  # OR this value with the value from the second register.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical non-equivalence of the value in the j-register with the value in the k-register into the i-register.
`[01][01][011][iii][jjj][kkk]`

```
Ri := Rj XOR Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC ^ R[k]  # XOR this value with the value from the second register.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical non-conjunction of the value in the j-register with the value in the k-register into the i-register.
`[01][01][100][iii][jjj][kkk]`

```
Ri := Rj NAND Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC & R[k]  # AND this value with the value from the second register.
    AC = !AC        # Calculate the logical inverse of this value.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical implication of the value in the j-register with the value in the k-register into the i-register.
`[01][01][101][iii][jjj][kkk]`

```
Ri := Rj NSAN Rk {
    AC = R[k]       # Retrieve the value from the second register.
    AC = !AC        # Calculate the logical inverse of this value.
    AC = AC & R[j]  # AND this value with the value from the first register.
    AC = !AC        # Calculate the logical inverse of this value.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical non-disjunction of the value in the j-register with the value in the k-register into the i-register.
`[01][01][110][iii][jjj][kkk]`

```
Ri := Rj NOR Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC | R[k]  # OR this value with the value from the second register.
    AC = !AC        # Calculate the logical inverse of this value.
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy the logical equivalence of the value in the j-register with the value in the k-register into the i-register.
`[01][01][111][iii][jjj][kkk]`

```
Ri := Rj NXOR Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = AC ^ R[k]  # XOR this value with the value from the second register.
    AC = !AC        # Calculate the logical inverse of this value.
    R[i] = AC       # Assign the result to the destination register.
}
```

### Relational Operations
`[01][10][***][***][***][***]`

Copy whether or not the value in the j-register is greater than the value in the k-register into the i-register.
`[01][10][001][iii][jjj][kkk]`

```
Ri := Rj << Rk {
    AC = R[k]       # Retrieve the value from the second register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[j]  # Add this value with the value from the first register.
    AC = 0          # Set the result to false.
    if F[N] {
        AC = -1     # Set the result to true.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy whether or not the value in the j-register is equal to the value in the k-register into the i-register.
`[01][10][010][iii][jjj][kkk]`

```
Ri := Rj == Rk {
    AC = R[k]       # Retrieve the value from the second register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[j]  # Add this value with the value from the first register.
    AC = 0          # Set the result to false.
    if F[Z] {
        AC = -1     # Set the result to true.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy whether or not the value in the j-register is not less than the value in the k-register into the i-register.
`[01][10][011][iii][jjj][kkk]`

```
Ri := Rj <= Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[k]  # Add this value with the value from the second register.
    AC = -1         # Set the result to true.
    if F[N] {
        AC = 0      # Set the result to false.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy whether or not the value in the j-register is less than the value in the k-register into the i-register.
`[01][10][100][iii][jjj][kkk]`

```
Ri := Rj >> Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[k]  # Add this value with the value from the second register.
    AC = 0          # Set the result to false.
    if F[N] {
        AC = -1     # Set the result to true.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy whether or not the value in the j-register is not equal to the value in the k-register into the i-register.
`[01][10][101][iii][jjj][kkk]`

```
Ri := Rj <> Rk {
    AC = R[j]       # Retrieve the value from the first register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[k]  # Add this value with the value from the second register.
    AC = -1         # Set the result to true.
    if F[Z] {
        AC = 0      # Set the result to false.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

Copy whether or not the value in the j-register is not greater than the value in the k-register into the i-register.
`[01][10][110][iii][jjj][kkk]`

```
Ri := Rj >= Rk {
    AC = R[k]       # Retrieve the value from the second register.
    AC = -AC        # Calculate the arithmetic inverse of this value.
    AC = AC + R[j]  # Add this value with the value from the first register.
    AC = -1         # Set the result to true.
    if F[N] {
        AC = 0      # Set the result to false.
    }
    R[i] = AC       # Assign the result to the destination register.
}
```

### Arithmetic Operations
`[01][11][***][***][***][***]`

Copy the value in the j-register right shifted one bit into the i-register.
`[01][11][000][iii][jjj][000]`

```
Ri := 0 > Rj {
    AC[1] = 0
    AC[2:16] = R[j][1:15]
    R[i] = AC
}
```

Copy the value in the j-register shifted right by the C bit into the i-register.
`[01][11][000][iii][jjj][001]`

```
Ri := C > Rj {
    AC[1] = C
    AC[2:16] = R[j][1:15]
    R[i] = AC
}
```

Copy the value in the j-register shifted right by the N bit into the i-register.
`[01][11][000][iii][jjj][010]`

```
Ri := N > Rj {
    AC[1] = N
    AC[2:16] = R[j][1:15]
    R[i] = AC
}
```

Copy the value in the j-register left shifted one bit into the i-register.
`[01][11][001][iii][jjj][000]`

```
Ri := Rj < 0 {
    AC[16] = 0
    AC[1:15] = R[j][2:16]
    R[i] = AC
}
```

Copy the value in the j-register shifted left by the C bit into the i-register.
`[01][11][001][iii][jjj][001]`

```
Ri := Rj < C {
    AC[16] = C
    AC[1:15] = R[j][2:16]
    R[i] = AC
}
```

Copy the additive inverse of the value in the j-register into the i-register.
`[01][11][011][iii][jjj][***]`

```
Ri := -Rj {
    AC = -R[j]
    R[i] = AC
}
```

Copy the value in the j-register plus an offset into the i-register.
`[01][11][100][iii][jjj][soo]`

```
Ri := Rj + offset {
    AC = IR[14:16]
    AC = AC + R[j]
    R[i] = AC
}
```

Copy the C bit plus the value in the j-register plus the value in the k-register into the i-register.
`[01][11][101][iii][jjj][kkk]`

```
Ri := C + Rj + Rk {
    AC[16] = C
    AC = AC + R[j]
    AC = AC + R[k]
    R[i] = AC
}
```

### LOAD

`[10][10][100][dst][***][***] llllllll llllllll`

```
literal => REG[D] {
    MEM[PC++) => REG[D]    # load the literal from memory
}
```

`[10][00][110][dst][adr][***]`

```
@(REG[A]) => REG[D] {
    MEM[REG[A]) => REG[D]  # load the value from memory
}
```

`[10][10][110][dst][adr][***] oooooooo oooooooo`

```
@(REG[A] + <offset>) => REG[D] {
    MEM[PC++) => AC        # load the offset from memory
    REG[A] + AC => AC         # add the offset to the address
    MEM[AC) => REG[D]      # load the value from memory
}
```

`[10][10][111][dst][adr][ind] oooooooo oooooooo`

```
@(REG[A] + <offset> + Reg<I>) => REG[D] {
    MEM[PC++) => AC        # load the offset from memory
    REG[A] + AC => AC         # add the offset to the address
    AC + Reg<I> => AC         # add the index to the address
    MEM[AC) => REG[D]      # load the value from memory
}
```

`[10][11][100][dst][***][***] aaaaaaaa aaaaaaaa`

```
@(<address>) => REG[D] {
    MEM[PC++) => AC        # load the address from memory
    MEM[AC) => REG[D]      # load the value from memory
}
```

`[10][11][101][dst][***][ind] aaaaaaaa aaaaaaaa`

```
@(<address> + Reg<I>) => REG[D] {
    MEM[PC++) => AC        # load the address from memory
    AC + Reg<I> => AC         # add the index to the address
    MEM[AC) => REG[D]      # load the value from memory
}
```

### SAVE

`[11][10][010][***][adr][***] llllllll llllllll`

```
<literal> => @(REG[A]) {
    MEM[PC++) => AC        # load the literal from memory
    AC => MEM[REG[A])      # save the literal to memory
}
```

`[11][00][110][src][adr][***]`

```
REG[S] => @(REG[A]) {
    REG[S] => MEM[REG[A])  # save the value to memory
}
```

`[11][10][110][src][adr][***] oooooooo oooooooo`

```
REG[S] => @(REG[A] + <offset>) {
    MEM[PC++) => AC        # load the offset from memory
    REG[A] + AC => AC         # add the offset to the address
    REG[S] => MEM[AC)      # save the value to memory
}
```

`[11][10][111][src][adr][ind] oooooooo oooooooo`

```
REG[S] => @(REG[A] + <offset> + Reg<I>) {
    MEM[PC++) => AC        # load the offset from memory
    REG[A] + AC => AC         # add the offset to the address
    AC + Reg<I> => AC         # add the index to the address
    REG[S] => MEM[AC)      # save the value to memory
}
```

`[11][11][100][src][***][***] aaaaaaaa aaaaaaaa`

```
REG[S] => @(<address>) {
    MEM[PC++) => AC        # load the address from memory
    REG[S] => MEM[AC)      # save the value to memory
}
```

`[11][11][101][src][***][ind] aaaaaaaa aaaaaaaa`

```
REG[S] => @(<address> + Reg<I>) {
    MEM[PC++) => AC        # load the address from memory
    AC + Reg<I> => AC         # add the index to the address
    REG[S] => MEM[AC)      # save the value to memory
}
```

