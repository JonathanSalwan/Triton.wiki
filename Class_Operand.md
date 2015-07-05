### Attributes of the Operand class

* **baseReg** ([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG))  
If the instruction contains a Load Effective Address operand, this attribute contains the base register otherwise IDREF.REG.INVALID.

* **displacement**  (integer)  
If the instruction contains a Load Effective Address operand, this attribute contains the displacement otherwise 0.

* **indexReg** ([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG))  
If the instruction contains a Load Effective Address operand, this attribute contains the index register otherwise IDREF.REG.INVALID.

* **memoryScale** (integer)  
If the instruction contains a Load Effective Address operand, this attribute contains the memory scale otherwise 0.

* **size**  (integer)  
Depends on the type of the operand. If the type of the operand is an immediate, this field doesn't matter and will be set at 0. However, if the type of the operand is a register or a memory access, this field describes the size of the register or the size of the memory access.  
`e.g: mov rax, byte ptr [rdx] -> op0.size = 8 and op1.size = 1`

* **type** ([IDREF.OPERAND](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPERAND))  
Represents the type of operand.  
`e.g register, immediate, memory read, memory write, lea`

* **value**  (intger or [IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG))  
This value depends on the type of the operand. For example, if the type of the operand is an immediate, the value field will be the value as integer of the immediate. However, if the type of the operand is a register, the value field will be an IDREF.REG.  
`e.g: mov eax, 51 -> op0.value = IDREF.REG.RAX and op1.value = 51`
