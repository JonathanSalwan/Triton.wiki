Here are all methods/constants exported over the Python bindings.

### Methods from the Triton module
* **addCallback(function, CB_BEFORE | CB_AFTER)**  
Add a callback before or after each instruction executed.

* **dumpStats(bool)**  
Enabled, statistics are displayed at the end of the execution.

* **dumpTrace(bool)**  
Enabled, the symbolic trace is displayed at the end of the execution.

* **bool isMemTainted(integer)**  
Returns true or false is the memory address is tainted.

* **bool isRegTainted(IDREF.REG)**  
Returns true or false is the register is tainted.

* **string opcodeToString(IDREF.OPCODE)**  
Returns a string with the opcode of the instruction.

* **runProgram()**  
Start the binary instrumentation over Pin.

* **startAnalysisFromAddr(integer)**  
Start the symbolic execution at a specific address.

* **startAnalysisFromSymbol(string)**  
Start the symbolic execution at a specific symbol.

* **stopAnalysisFromAddr(integer)**  
Stop the symbolic execution at a specific address.

* **taintRegFromAddr(addr, [reg1, reg2, ...])**  
Taint registers when an address is executed.

* **untaintRegFromAddr(addr, [reg1, reg2, ...])**  
Untaint registers when an address is executed.

### Constants from the Triton module

* [IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG)
* [IDREF.FLAG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-FLAG)
* [IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE)

* **IDREF.REG.RAX**: Reference to the register RAX
* **IDREF.REG.RBX**: Reference to the register RBX
* **IDREF.REG.RCX**: Reference to the register RCX
* **IDREF.REG.RDX**: Reference to the register RDX
* **IDREF.REG.RDI**: Reference to the register RDI
* **IDREF.REG.RSI**: Reference to the register RSI
* **IDREF.REG.RBP**: Reference to the register RBP
* **IDREF.REG.RSP**: Reference to the register RSP
* **IDREF.REG.RIP**: Reference to the register RIP
* **IDREF.REG.R8**: Reference to the register R8
* **IDREF.REG.R9**: Reference to the register R9
* **IDREF.REG.R10**: Reference to the register R10
* **IDREF.REG.R11**: Reference to the register R11
* **IDREF.REG.R12**: Reference to the register R12
* **IDREF.REG.R13**: Reference to the register R13
* **IDREF.REG.R14**: Reference to the register R14
* **IDREF.REG.R15**: Reference to the register R15
* **IDREF.REG.XMM0**: Reference to the register XMM0
* **IDREF.REG.XMM1**: Reference to the register XMM1
* **IDREF.REG.XMM2**: Reference to the register XMM2
* **IDREF.REG.XMM3**: Reference to the register XMM3
* **IDREF.REG.XMM4**: Reference to the register XMM4
* **IDREF.REG.XMM5**: Reference to the register XMM5
* **IDREF.REG.XMM6**: Reference to the register XMM6
* **IDREF.REG.XMM7**: Reference to the register XMM7
* **IDREF.REG.XMM8**: Reference to the register XMM8
* **IDREF.REG.XMM9**: Reference to the register XMM9
* **IDREF.REG.XMM10**: Reference to the register XMM10
* **IDREF.REG.XMM11**: Reference to the register XMM11
* **IDREF.REG.XMM12**: Reference to the register XMM12
* **IDREF.REG.XMM13**: Reference to the register XMM13
* **IDREF.REG.XMM14**: Reference to the register XMM14
* **IDREF.REG.XMM15**: Reference to the register XMM15
* **IDREF.FLAG.AF**: Reference to the flag AF
* **IDREF.FLAG.CF**: Reference to the flag CF
* **IDREF.FLAG.DF**: Reference to the flag DF
* **IDREF.FLAG.IF**: Reference to the flag IF
* **IDREF.FLAG.OF**: Reference to the flag OF
* **IDREF.FLAG.PF**: Reference to the flag PF
* **IDREF.FLAG.SF**: Reference to the flag SP
* **IDREF.FLAG.TF**: Reference to the flag TF
* **IDREF.FLAG.ZF**: Reference to the flag ZF
* **CB_BEFORE**: Used as argument on the addCallback() function to specify if the callback must be called before the instruction processing.
* **CB_AFTER**: Used as argument on the addCallback() function to specify if the callback must be called after the instruction processing.