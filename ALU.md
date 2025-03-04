<img src="https://craterdog.com/images/CraterDog.png" width="50%">

### Overview
Much of the work done by the processor is delegated to an arithmetic/logic unit
(ALU) that performs various operations on the values in the registers and
generates a result that is also stored in a register.

![ALU Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/ALU%20Design.jpg)

### Arithmetic/Logic Unit
The ALU takes two 16 bit data values `X` and `Y` and performs an operation on
them determined by some control bits decoded from the instruction and results in
another 16 bit data value `Z`.  The `FC`, `FV`, `FN` and `FZ` status flags are
set depending on the value of the output.  The ALU is split up into four
subcomponents each that specializes in a specific type of operation.

#### Logic Unit
The logic unit implements bit-wise logical operations on the data values stored
in the `X` and `Y` registers:
 * `Rx AND Ry`
 * `NOT (Rx AND Ry)`
 * `Rx SAN Ry`
 * `NOT (Rx SAN Ry)`
 * `Rx IOR Ry`
 * `NOT (Rx IOR Ry)`
 * `Rx XOR Ry`
 * `NOT (Rx XOR Ry)`

![Logic Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Logic%20Unit%20Design.jpg)

#### Boolean Unit
The boolean unit implements logical operations that return a boolean value result:
 * `FALSE` (i.e. `0x0000`)
 * `Rx << Ry`
 * `Rx == Ry`
 * `Rx <= Ry`
 * `Rx >> Ry`
 * `Rx <> Ry`
 * `Rx >= Ry`
 * `TRUE` (i.e. `0xFFFF`)

![Boolean Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Boolean%20Unit%20Design.jpg)

#### Binary Unit
The binary unit implements arithmetic on two data values and may take into
account the value of the carry flag `FC` from the previous operation.
 * `Rx + 1`
 * `Rx - 1`
 * `Rx + 2`
 * `Rx - 2`
 * `Rx + 4`
 * `Rx - 4`
 * `Rx + Ry + FC`
 * `Rx - Ry - FC`

![Binary Unit Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Binary%20Unit%20Design.jpg)

#### Unary Unit
The unary unit implements arithmetic on a single data values and may take into
account the value of the carry flag `FC` from the previous operation.
 * `RANDOM`
 * `1`
 * `Rx`
 * `NOT Rx`
 * `-Rx`
 * `Rx / 2`
 * `Rx <- FC`
 * `FC -> Rx`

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
`FC` and sets the carry out flag `FC` and overflow flag `FV` based on the
result.

![Full Adder Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Full%20Adder%20Design.jpg)

#### Bit Shifter
A bit shifter shifts a 16 bit data value either right or left by one bit.  If
shifted to the right, the sign may be extended or the current value of the carry
flag `FC` may be shifted in on the left.  If shifted to the left, the current
value of the carry `FC` flag is shifted in on the right.

![Bit Shifter Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Bit%20Shifter%20Design.jpg)

#### True Random Number Generator
A true random number generator (TRNG) is a combination of analog and digital
circuitry that generates bits that are statistically random.  These bits are
used to define a random data value and an associated random carry flag `FC` bit
and the resulting `FV`, `FN` and `FZ` flags values.

