<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Each instruction for the simple processor is split up into sequences of bits
that determine part of the semantics of the specific instruction.

![Instruction Format](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Instruction%20Format.jpg)

### Instruction Set
The instruction set for this processor consists of 43 instructions and one
pseudo instruction (`SKIP`) which is equivalent to the `JUMP BY 1` instruction
(the traditional "NOP" instruction).

Except during the boot process (i.e. `FB` is true) the `Rz` register cannot be
any of the system registers to ensure the integrity of the processor.  The `Rx`
and `Ry` registers may be any of the eight registers.  Similarly, only the user
status flags may be set or cleared, again to ensure the integrity of the
processor.

#### Control Instructions
The control instructions set the program counter `PC` to a new location in
memory.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `SKIP`                      | `0000000000000000` | Do nothing.                    |
| `JUMP BY offset`            | `00oooooooooooooo` | Jump by `[-8192..8191]`.       |

#### Status Instructions
The status instructions are associated with a status flag.  They may cause the
program counter to be modified by an offset if a specified status flag is true.
The user status flags may be set or cleared.  The system status flags can only
be modified indirectly as the result of another instruction.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `BRANCH ON Fn BY offset`    | `010nnnnooooooooo` | If `Fn` jump by `[-256..255]`. |
| `CLEAR Fn`                  | `0110nnn---------` | Set flag `F[1..7C]` to false.  |
| `SET Fn`                    | `0111nnn---------` | Set flag `F[1..7C]` to true.   |

#### ALU Instructions
The arithmetic/logic unit instructions are split into four types of operations.

**Unary Operations**

Each unary operation tells the ALU which unary function to perform—optionally
involving the carry flag `FC`.  The result of the function is stored in a
register.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `Rz := RANDOM`              | `1000000------zzz` | Put a random number in `Rz`.   |
| `Rz := 1`                   | `1000001------zzz` | Put `0x0001` in `Rz`.          |
| `Rz := Rx`                  | `1000010xxx---zzz` | Put the value of `Rx` in `Rz`. |
| `Rz := NOT Rx`              | `1000011xxx---zzz` | One's complement of `Rx`.      |
| `Rz := -Rx`                 | `1000100xxx---zzz` | Two's complement of `Rx`.      |
| `Rz := Rx / 2`              | `1000101xxx---zzz` | `Rx` shifted right with sign.  |
| `Rz := Rx <- FC`            | `1000110xxx---zzz` | `Rx` shifted left with carry.  |
| `Rz := FC -> Rx`            | `1000111xxx---zzz` | `Rx` shifted right with carry. |

**Binary Operations**

Each binary operation tells the ALU which binary function to perform—again
optionally involving the carry flag `FC`.  The result of the function is
stored in a register.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `Rz := Rx + 1`              | `1001000xxx---zzz` | Put `Rx` plus `1` in `Rz`.     |
| `Rz := Rx - 1`              | `1001001xxx---zzz` | Put `Rx` minus `1` in `Rz`.    |
| `Rz := Rx + 2`              | `1001010xxx---zzz` | Put `Rx` plus `2` in `Rz`.     |
| `Rz := Rx - 2`              | `1001011xxx---zzz` | Put `Rx` minus `2` in `Rz`.    |
| `Rz := Rx + 4`              | `1001100xxx---zzz` | Put `Rx` plus `4` in `Rz`.     |
| `Rz := Rx - 4`              | `1001101xxx---zzz` | Put `Rx` minus `4` in `Rz`.    |
| `Rz := Rx + Ry + FC`        | `1001110xxx---zzz` | Put `Rx` plus `Ry` in `Rz`.    |
| `Rz := Rx - Ry - FC`        | `1001111xxx---zzz` | Put `Rx` minus `Ry` in `Rz`.   |

**Boolean Operations**

Each boolean operation tells the ALU which boolean function to perform.
The result of the function is a boolean value (`TRUE` or `FALSE`) and is
stored in a register.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `Rz := FALSE`               | `1010000------zzz` | Put `0x0000` in `Rz`.          |
| `Rz := Rx << Ry`            | `1010001xxxyyyzzz` | `Rx` is less than `Ry`.        |
| `Rz := Rx == Ry`            | `1010010xxxyyyzzz` | `Rx` is equal to `Ry`.         |
| `Rz := Rx <= Ry`            | `1010011xxxyyyzzz` | `Rx` is not greater than `Ry`. |
| `Rz := Rx >> Ry`            | `1010100xxxyyyzzz` | `Rx` is greater than `Ry`.     |
| `Rz := Rx <> Ry`            | `1010101xxxyyyzzz` | `Rx` is not equal to `Ry`.     |
| `Rz := Rx >= Ry`            | `1010110xxxyyyzzz` | `Rx` is not less than `Ry`.    |
| `Rz := TRUE`                | `1010111------zzz` | Put `0xFFFF` in `Rz`.          |

**Logic Operations**

Each logic operation tells the ALU which bit-wise function to perform on the
data values stored in two registers.  The result of the function is stored in
a third register.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `Rz := Rx AND Ry`           | `1011000xxxyyyzzz` | Perform a bit-wise AND.        |
| `Rz := NOT (Rx AND Ry)`     | `1011001xxxyyyzzz` | Perform a bit-wise NAND.       |
| `Rz := Rx SAN Ry`           | `1011010xxxyyyzzz` | Perform a bit-wise SAN.        |
| `Rz := NOT (Rx SAN Ry)`     | `1011011xxxyyyzzz` | Perform a bit-wise NSAN.       |
| `Rz := Rx IOR Ry`           | `1011100xxxyyyzzz` | Perform a bit-wise IOR.        |
| `Rz := NOT (Rx IOR Ry)`     | `1011101xxxyyyzzz` | Perform a bit-wise NIOR.       |
| `Rz := Rx XOR Ry`           | `1011110xxxyyyzzz` | Perform a bit-wise XOR.        |
| `Rz := NOT (Rx XOR Ry)`     | `1011111xxxyyyzzz` | Perform a bit-wise NXOR.       |

#### Memory Instructions
The memory instructions are used to read data from, and write data to, specific
memory locations.  They are also used to read in a web request and write out the
generated response.

| Mnemonic                    | Instruction        | Description
|-----------------------------|--------------------|--------------------------------|
| `Rz <- INPUT`               | `1100001------zzz` | Read `Rz` from input.          |
| `Ry -> OUTPUT`              | `1101010---yyy---` | Write `Ry` to output.          |
| `Rz <- constant`            | `1110001------zzz` | Load `Rz` with constant.       |
| `Rz <- @(Rx)`               | `1110101xxx---zzz` | Load `Rz` from memory address. |
| `Ry -> @(Rx)`               | `1111110xxxyyy---` | Store `Ry` in memory address.  |
| `RESET`                     | `1111111111111111` | Reset registers and memory.    |

