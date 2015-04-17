Here are all methods/constants exported over the Python bindings.

### Methods from the Triton module
* **addCallback(function, CB_BEFORE | CB_AFTER)**  
Add a callback before or after each instruction executed. All code executed inside a callback function is executed during the instrumentation. A callback takes an [Instruction](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) class as argument.

* **dumpStats(bool)**  
Enabled, statistics are displayed at the end of the instrumentation.

* **dumpTrace(bool)**  
Enabled, the symbolic trace is displayed at the end of the instrumentation.

* **getBacktrackedSymExpr(integer SEId)**  
Returns the backtracked symbolic expression as string from a symbolic expression id.  
e.g: `(assert (= (bvsub ((_ extract 31 0) ((_ extract 31 0) (bvxor ((_ extract 31 0) (bvsub ((_ extract 31 0) ((_ sign_extend 24) ((_ extract 7 0) SymVar_0))) (_ bv1 32))) (_ bv85 32)))) ((_ extract 31 0) ((_ sign_extend 24) ((_ extract 7 0) ((_ zero_extend 24) (_ bv49 8)))))) (_ bv0 32)))
`

* **getMemSymbolicID(integer addr)**  
Returns the memory symbolic reference or UNSET if it is not yet set.

* **getMemValue(integer addr, integer readSize)**  
Returns the current value of the target memory. The read size must be 8, 4, 2 or 1.

* **getRegSymbolicID([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns the register symbolic reference or UNSET if it is not yet set.

* **getRegValue([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns the current value of the register.

* **getSymExpr(integer SEId)**  
Returns a [SymbolicElement](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicElement) class corresponding to the symbolic element ID.

* **isMemTainted(integer addr)**  
Returns true or false is the memory address is tainted. Mainly used inside a callback function to know if the current register state is tainted. Outside a callback function, this function will always return false.

* **isRegTainted([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns true or false is the register is tainted. Mainly used inside a callback function to know if the current memory state is tainted. Outside a callback function, this function will always return false.

* **opcodeToString([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE) opcode)**  
Returns a string with the opcode of the instruction.

* **runProgram()**  
Start the binary instrumentation over Pin.

* **setMemValue(integer addr, integer writeSize, integer value)**  
Inject value directly in memory. The address must be a page with the WRITE flag and the writeSize must be a 8, 4, 2 or 1.

* **startAnalysisFromAddr(integer addr)**  
Start the symbolic execution at a specific address.

* **startAnalysisFromSymbol(string symbol)**  
Start the symbolic execution at a specific symbol.

* **stopAnalysisFromAddr(integer addr)**  
Stop the symbolic execution at a specific address.

* **taintMem(integer addr)**  
Taint the memory address.

* **taintReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Taint the register.

* **taintRegFromAddr(integer addr, [[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, ...])**  
Taint registers when an address is executed.

* **untaintMem(integer addr)**  
Untaint the memory address.

* **untaintReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Untaint the register.

* **untaintRegFromAddr(integer addr, [[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, ...])**  
Untaint registers when an address is executed.

### Constants from the Triton module

* **[IDREF.FLAG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-FLAG)**  
Flags reference.

* **[IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE)**  
Opcodes references.

* **[IDREF.OPCODE_CATEGORY](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE_CATEGORY)**  
Opcodes category references.

* **[IDREF.OPERAND](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPERAND)**  
Operand type references.

* **[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG)**  
Registers reference.

* **CB_BEFORE**  
Used as argument on the addCallback() function to specify if the callback must be called before the instruction processing.

* **CB_AFTER**  
Used as argument on the addCallback() function to specify if the callback must be called after the instruction processing.

* **UNSET**  
Used by the taint engine and the symbolic engine to define a register/memory not set.