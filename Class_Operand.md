### Attributes of the Operand class

* **getBaseReg()**  
If the instruction contains a Load Effective Address operand, this method returns the base register as [IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) otherwise IDREF.REG.INVALID.

* **getDisplacement()**  
If the instruction contains a Load Effective Address operand, this method returns the displacement as integer otherwise 0.

* **getIndexReg()**  
If the instruction contains a Load Effective Address operand, this method returns the index register as [IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) otherwise IDREF.REG.INVALID.

* **getMemoryScale()**  
If the instruction contains a Load Effective Address operand, this method returns the memory scale as integer otherwise 0.

* **getSize()**  
Returns the size of the operand as integer.  
`e.g: mov rax, byte ptr [rdx] -> op0.size = 8 and op1.size = 1`

* **getType()**  
Returns the type of operand as [IDREF.OPERAND](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPERAND).  
`e.g register, immediate, memory read, memory write, lea`

* **getValue()**  
Returns the value as integer if it's an immediate operand, returns the register id as [IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) if it's a register operand or returns the memory value if it's a memory operand.  
`e.g: mov eax, 51 -> op0.value = IDREF.REG.RAX and op1.value = 51`