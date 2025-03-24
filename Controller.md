<img src="https://craterdog.com/images/CraterDog.png" width="30%">

### Overview
The controller decodes each instruction and delegates different parts of the
instruction to the ALU, registers and memory.

![Controller Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Controller%20Design.jpg)

### Decoder
The controller uses a decoder to translate each instruction into a set of
signals that are used by the rest of the processor.

![Decoder Design](https://raw.githubusercontent.com/wiki/craterdog/go-simple-processor/docs/images/Decoder%20Design.jpg)

