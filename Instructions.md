[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Each instruction for the simple processor is split up into sequences of bits
that determine part of the semantics of the specific instruction.

![Instruction Format](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Instruction%20Format.jpg)

### Instruction Set
The instruction set for this processor consists of the 46 types of instructions
listed below.  It is a very compact instruction set that is easy to decode by
the controller.

Many of the instruction types specify registers (i.e. `Rx`, `Ry` and `Rz`) to be
used during the execution of the instruction.  For a handler instruction the
`Rz` register cannot be any of the system registers to ensure the integrity of
the processor.  The `Rx` and `Ry` registers may be any of the eight registers.

Similarly, only the user status flags may be explicitly set or cleared—again to
ensure the integrity of the processor.

#### Unconditional Jump Instructions
Jump instructions add a positive or negative offset to the current value in the
program counter `PC`.  An offset of zero is considered a `SKIP` instruction
which simply leaves the program counter pointing to the next instruction in
memory.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `SKIP`                      | `0000000000000000` | Do nothing (i.e. a `NOP`).     |
| `JUMP BY offset`            | `00oooooooooooooo` | Always jump by the offset.     |

The possible range of the offset is `[-8192..8191]` which includes zero for the
`SKIP` instruction.

#### Qualified Branch Instructions
Conditional branch instructions use the value of a status flag to determine
whether or not to add a positive or negative offset to the current value in the
program counter `PC`.

Alternatively, the _user_ status flags may be set or cleared and an optional
offset specified that is unconditionally added to the program counter.  The
_system_ status flags can only be modified indirectly as the result other
instructions.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `CLEAR Fn`                  | `0100nnn000000000` | Clear flag `F[1..7C]`.         |
| `CLEAR Fn BRANCH BY offset` | `0100nnnooooooooo` | Clear flag and branch.         |
| `SET Fn`                    | `0101nnn000000000` | Set flag `F[1..7C]`.           |
| `SET Fn BRANCH BY offset`   | `0101nnnooooooooo` | Set flag and branch.           |
| `ON Fn BRANCH BY offset`    | `011snnnooooooooo` | If flag is set then branch.    |

The `s` bit determines whether or not the flag is a system flag.  The possible
range of the offset is `[-256..255]`.  An offset of zero leaves the program
counter pointing to the next instruction in memory.

#### Arithmetic/Logic Instructions
The arithmetic/logic unit (ALU) instructions are split into four types of operations.

*Unary Operations*

Each unary operation tells the ALU which unary function to perform—optionally
involving the carry flag `FC`.  The result of the function is stored in a
register.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `Rz := RANDOM`              | `1000000------zzz` | Put a random number in `Rz`.   |
| `Rz := 1`                   | `1000001------zzz` | Put `0x0001` in `Rz`.          |
| `Rz := Rx`                  | `1000010xxx---zzz` | Put the value of `Rx` in `Rz`. |
| `Rz := NOT Rx`              | `1000011xxx---zzz` | One's complement of `Rx`.      |
| `Rz := -Rx`                 | `1000100xxx---zzz` | Two's complement of `Rx`.      |
| `Rz := Rx / 2`              | `1000101xxx---zzz` | `Rx` shifted right with sign.  |
| `Rz := Rx <- FC`            | `1000110xxx---zzz` | `Rx` shifted left with carry.  |
| `Rz := FC -> Rx`            | `1000111xxx---zzz` | `Rx` shifted right with carry. |

*Binary Operations*

Each binary operation tells the ALU which binary function to perform—again
optionally involving the carry flag `FC`.  The result of the function is
stored in a register.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `Rz := Rx + 1`              | `1001000xxx---zzz` | Put `Rx` plus `1` in `Rz`.     |
| `Rz := Rx - 1`              | `1001001xxx---zzz` | Put `Rx` minus `1` in `Rz`.    |
| `Rz := Rx + 2`              | `1001010xxx---zzz` | Put `Rx` plus `2` in `Rz`.     |
| `Rz := Rx - 2`              | `1001011xxx---zzz` | Put `Rx` minus `2` in `Rz`.    |
| `Rz := Rx + 4`              | `1001100xxx---zzz` | Put `Rx` plus `4` in `Rz`.     |
| `Rz := Rx - 4`              | `1001101xxx---zzz` | Put `Rx` minus `4` in `Rz`.    |
| `Rz := Rx + Ry + FC`        | `1001110xxxyyyzzz` | Put `Rx` plus `Ry` in `Rz`.    |
| `Rz := Rx - Ry - FC`        | `1001111xxxyyyzzz` | Put `Rx` minus `Ry` in `Rz`.   |

*Boolean Operations*

Each boolean operation tells the ALU which boolean function to perform.
The result of the function is a boolean value (`TRUE` or `FALSE`) and is
stored in a register.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `Rz := FALSE`               | `1010000------zzz` | Put `0x0000` in `Rz`.          |
| `Rz := Rx << Ry`            | `1010001xxxyyyzzz` | `Rx` is less than `Ry`.        |
| `Rz := Rx == Ry`            | `1010010xxxyyyzzz` | `Rx` is equal to `Ry`.         |
| `Rz := Rx <= Ry`            | `1010011xxxyyyzzz` | `Rx` is not greater than `Ry`. |
| `Rz := Rx >> Ry`            | `1010100xxxyyyzzz` | `Rx` is greater than `Ry`.     |
| `Rz := Rx <> Ry`            | `1010101xxxyyyzzz` | `Rx` is not equal to `Ry`.     |
| `Rz := Rx >= Ry`            | `1010110xxxyyyzzz` | `Rx` is not less than `Ry`.    |
| `Rz := TRUE`                | `1010111------zzz` | Put `0xFFFF` in `Rz`.          |

*Bitwise Logic Operations*

Each bitwise logic operation tells the ALU which function to perform on the
data values stored in two registers.  The result of the function is stored in
a third register.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `Rz := Rx AND Ry`           | `1011000xxxyyyzzz` | Perform a bit-wise AND.        |
| `Rz := NOT (Rx AND Ry)`     | `1011001xxxyyyzzz` | Perform a bit-wise NAND.       |
| `Rz := Rx SAN Ry`           | `1011010xxxyyyzzz` | Perform a bit-wise SAN\*.      |
| `Rz := NOT (Rx SAN Ry)`     | `1011011xxxyyyzzz` | Perform a bit-wise NSAN.       |
| `Rz := Rx IOR Ry`           | `1011100xxxyyyzzz` | Perform a bit-wise IOR\*.      |
| `Rz := NOT (Rx IOR Ry)`     | `1011101xxxyyyzzz` | Perform a bit-wise NIOR.       |
| `Rz := Rx XOR Ry`           | `1011110xxxyyyzzz` | Perform a bit-wise XOR.        |
| `Rz := NOT (Rx XOR Ry)`     | `1011111xxxyyyzzz` | Perform a bit-wise NXOR.       |

\* The `SAN` function is the—often missing—fourth logic function (formally named
*material nonimplication*) and the `IOR` function is the same as the typical `OR`
function but named as such to make it clear that it is an _inclusive or_ rather
than an _exclusive or_ which is named `XOR`.

For a full definition of each bit-wise logic function refer to the iconography
reference shown
[here](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Iconography.jpg).

#### Memory Access Instructions
The memory instructions are used to read data from, and write data to, specific
memory locations.  They are also used to read in a web request and write out the
generated response.

| Mnemonic                    | Instruction        | Description                    |
|-----------------------------|--------------------|--------------------------------|
| `IR <- @(PC++)`             | `1100000111---110` | Load `IR` with an instruction. |
| `Rz <- @(PC++)`             | `1100001111---zzz` | Load `Rz` with a constant\*.   |
| `Rz <- @(Rx)`               | `1100101xxx---zzz` | Load `Rz` from memory address. |
| `Ry -> @(Rx)`               | `1101110xxxyyy---` | Write `Ry` to memory address.  |
| `Rz <- INPUT`               | `1110001------zzz` | Load `Rz` with input.          |
| `Ry -> OUTPUT`              | `1111010---yyy---` | Write `Ry` to output.          |
| `RESET`                     | `1111111111111111` | Reset registers and memory.    |

\* The `Rz <- @(PC++)` instruction pulls the value of the constant from the next
location in memory and increments the program counter `PC` by one.  It is the
only two word instruction in the instruction set.

Both the `INPUT` and `OUTPUT` instructions use the `0xFFFF` memory mapped
address.
