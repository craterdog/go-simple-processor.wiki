<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
Much of the work done by the processor is delegated to an arithmetic/logic unit
(ALU) that performs various operations on the values in the registers and
generates a result that is also stored in a register.

![ALU Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/ALU%20Design.jpg)

### Arithmetic/Logic Unit
The ALU takes two 16 bit data values `A` and `B` and performs an operation on
them determined by some control bits decoded from the instruction and results in
another 16 bit data value `C`.  The carry flag `FC` and overflow flag `FV` are
set depending on the value of the output.  The ALU is split up into four
subcomponents each that specializes in a specific type of operation.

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

