### Description of the Instruction class

This class contains all information about an instruction. When a callback is setup by the triton.addCallback() function, this class will be sent as the first argument of the callback.

### Attributes of the Instruction class

* **address** (integer)
* **assembly** (string)
* **isBranch** (bool)
* **opcode** ([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE))
* **opcodeCategory** ([IDREF.OPCODE_CATEGORY](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE_CATEGORY))
* **symbolicElements** (list of [SymbolicElement](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicElement))
* **routineName** (string)
* **threadId** (integer)
