### Instruction Format
An instruction is either one or two words long, each word being 16 bits.  The
first word is the actual instruction and the second word is an *optional* data
value.  The instructions are grouped by type:
 * Program Control
 * Assignment Operations
 * Boolean Operations
 * Relational Operations
 * Arithmetic Operations
 * Memory Access

### Program Control
The flow of control for a program is determined by the program counter (PC) and
the instructions loaded into the instruction register (IR) and accumulator (AC)
from memory.
```
do {
    IR = M[PC]   # Fetch the next instruction from memory.
    PC = PC + 1  # Increment the program counter.
    execute()    # Execute the instruction.
} while PC > 0   # Until the program counter goes back to zero.
```
Each memory address refers to a word (16 bits) rather than a byte (8 bits).
`[00][*][*************]`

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

