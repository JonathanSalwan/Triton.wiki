### Description of the Instruction class

This class contains all information about an instruction. When a callback is setup by the `triton.addCallback()` function, this class will be sent as the first argument of the callback.

```python
def my_callback(instruction):
    print instruction.getAddress()
    print instruction.getDisassembly()
    print instruction.getRoutineName()

    for se in instruction.getSymbolicExpressions():
        print se.getAst()

if __name__ == '__main__':
    addCallback(my_callback, IDREF.CALLBACK.AFTER)
    runProgram()
```

### Attributes of the Instruction class

* **getAddress()**  
Returns the address of the instruction in memory as integer.  
e.g: `0x4005ab`

* **getDisassembly()**  
Returns the disassembly of the instruction as string.  
e.g: `movsx eax, al`

* **getBaseAddress()**  
Returns the base address as integer where the binary is loaded in memory.  
e.g: `0x400000`

* **getImageName()**  
Returns the image name of the instruction as string.  
e.g: `your_binary_name`, `libc.so`, ...

* **getOffset()**  
Returns the offset of the instruction from the base address (`self.baseAddress`).  
e.g: `0x5ab`

* **getOpcode()** ([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE))  
Returns the opcode of the instruction as ([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE)).

* **getOpcodeCategory()**  
Returns the opcode category of the instruction as ([IDREF.OPCODE_CATEGORY](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE_CATEGORY)).

* **getOperands()**  
Returns the list of operands as (list of [Operand](https://github.com/JonathanSalwan/Triton/wiki/Class_Operand)).

* **getSymbolicExpressions()**  
The list of the symbolic expression as (list of [SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression)). This list represents the semantics of the instruction.

* **getRoutineName()**  
Returns the routine name of the instruction as string.  
e.g: `main`

* **getSectionName()**  
Returns the section name of the instruction as string.  
e.g: `.text`

* **getThreadId()**  
Returns the thread id of the instruction as integer.

* **isBranch**  
Returns true or false if the instruction is a branch.  
This is an alias of `getOpcodeCategory() == IDREF.OPCODE_CATEGORY.COND_BR`