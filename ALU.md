[<img src="https://craterdog.com/images/CraterDog.png" width="30%">](https://craterdog.com)

### Overview
Much of the work done by the processor is delegated to an arithmetic/logic unit
(ALU) that performs various operations on the values in the registers and
generates a result that is also stored in a register.

![ALU Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/ALU%20Design.jpg)

### Interface
The interface to the ALU is made up of control signals, data values and status
flags.

#### Control
A five bit `function` control signal is used to tell the ALU which function to
perform.  There are a total of 32 functions possible that are split across four
subcomponents.  The first two bits of the `function` signal determine the
subcomponent, and the subsequent three bits determine the actual function within
the subcomponent.

#### Data
The ALU takes two 16 bit data values `A` and `B` on which the function is
performed.  The result of the function is then stored in another 16 bit data
value `C`.  Note that not all functions use the `A` and `B` data values.

#### Flags
The carry in flag `FC` from the previous result is passed into the ALU and the
resulting carry out flag `FC` and overflow flag `FV` are set based on the result
of the function.

### Subcomponents
The ALU is split up into four subcomponents that each specialize in a specific
class of function.

#### Logic Unit
The logic unit implements bit-wise logical operations on the `A` and `B` data
values:
 * `A AND B`
 * `NOT (A AND B)`
 * `A SAN B`
 * `NOT (A SAN B)`
 * `A IOR B`
 * `NOT (A IOR B)`
 * `A XOR B`
 * `NOT (A XOR B)`

![Logic Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Logic%20Unit%20Design.jpg)

For a full definition of each bit-wise logic function refer to the iconography
reference shown
[here](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Iconography.jpg).

#### Boolean Unit
The boolean unit implements logical operations that return a boolean value result:
 * `FALSE` (i.e. `0x0000`)
 * `A << B`
 * `A == B`
 * `A <= B`
 * `A >> B`
 * `A <> B`
 * `A >= B`
 * `TRUE` (i.e. `0xFFFF`)

![Boolean Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Boolean%20Unit%20Design.jpg)

#### Binary Unit
The binary unit implements arithmetic on two data values and may take into
account the value of the carry flag `FC` from the previous operation.
 * `A + 1`
 * `A - 1`
 * `A + 2`
 * `A - 2`
 * `A + 4`
 * `A - 4`
 * `A + B + FC`
 * `A - B - FC`

![Binary Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Binary%20Unit%20Design.jpg)

#### Unary Unit
The unary unit implements arithmetic on a single data values and may take into
account the value of the carry flag `FC` from the previous operation.
 * `RANDOM`
 * `1`
 * `A`
 * `NOT A`
 * `-A`
 * `A / 2`
 * `A <- FC`
 * `FC -> A`

![Unary Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Unary%20Unit%20Design.jpg)

### Additional Components
The four subunits within the ALU utilize some additional components for specific
tasks.

#### Sign Detector
A sign detector is used to determine whether a result is negative, zero, or
positive.

![Sign Detector Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Sign%20Detector%20Design.jpg)

#### Full Adder
A full adder returns the sum of two 16 bit data values plus the carry in flag
and sets the carry out flag and overflow flag based on the result.

![Full Adder Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Full%20Adder%20Design.jpg)

#### Bit Shifter
A bit shifter shifts a 16 bit data value either right or left by one bit.  If
shifted to the right, the sign may be extended or the current value of the carry
flag may be shifted in on the left.  If shifted to the left, the current value
of the carry flag is shifted in on the right.

![Bit Shifter Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Bit%20Shifter%20Design.jpg)

#### True Random Number Generator
A true random number generator (TRNG) is a combination of analog and digital
circuitry that generates bits that are statistically random.  These bits are
used to define a random data value and an associated random carry flag.

