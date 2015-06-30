### Description of the Instruction class

This class contains all information about an instruction. When a callback is setup by the `triton.addCallback()` function, this class will be sent as the first argument of the callback.

```python
def my_callback(instruction):
    print instruction.address
    print instruction.assembly
    print instruction.routineName

    for se in instruction.symbolicExpressions:
        print se.expression

if __name__ == '__main__':
    addCallback(my_callback, IDREF.CALLBACK.AFTER)
    runProgram()
```

### Attributes of the Instruction class

* **address** (integer)  
Address of the instruction in memory.  
e.g: `0x4005ab`

* **assembly** (string)  
The assembly of the instruction.  
e.g: `movsx eax, al`

* **baseAddress** (integer)  
The base address where the binary is loaded in memory.  
e.g: `0x400000`

* **imageName** (string)  
The image name of the instruction.  
e.g: `your_binary_name`, `libc.so`, ...

* **isBranch** (bool)  
Returns trus or false if the instruction is a branch.  
This is an alias of `opcodeCategory == IDREF.OPCODE_CATEGORY.COND_BR`

* **offset** (integer)  
The offset of the instruction from the base address (`self.baseAddress`).  
e.g: `0x5ab`

* **opcode** ([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE))  
Opcode of the instruction.

* **opcodeCategory** ([IDREF.OPCODE_CATEGORY](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE_CATEGORY))  
Opcode category of the instruction.

* **operands** (list of [Operand](https://github.com/JonathanSalwan/Triton/wiki/Class_Operand))  
The list of operands.

* **symbolicExpressions** (list of [SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression))  
The list of the symbolic expression. This list represents the semantics of the instruction.

* **routineName** (string)  
The routine name of the instruction.  
e.g: `main`

* **sectionName** (string)  
The section name of the instruction.  
e.g: `.text`

* **threadId** (integer)  
The thread id of the instruction.