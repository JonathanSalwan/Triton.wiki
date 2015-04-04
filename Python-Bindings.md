Here are all methods/constants exported over the Python bindings.

### Methods from the Triton module
* **addCallback(function, CB_BEFORE | CB_AFTER)**  
Add a callback before or after each instruction executed.

* **dumpStats(bool)**  
Enabled, statistics are displayed at the end of the execution.

* **dumpTrace(bool)**  
Enabled, the symbolic trace is displayed at the end of the execution.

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

* **ID_RAX**: Reference to the register RAX
* **ID_RBX**: Reference to the register RBX
* **ID_RCX**: Reference to the register RCX
* **ID_RDX**: Reference to the register RDX
* **ID_RDI**: Reference to the register RDI
* **ID_RSI**: Reference to the register RSI
* **ID_RBP**: Reference to the register RBP
* **ID_RSP**: Reference to the register RSP
* **ID_RIP**: Reference to the register RIP
* **ID_R8**: Reference to the register R8
* **ID_R9**: Reference to the register R9
* **ID_R10**: Reference to the register R10
* **ID_R11**: Reference to the register R11
* **ID_R12**: Reference to the register R12
* **ID_R13**: Reference to the register R13
* **ID_R14**: Reference to the register R14
* **ID_R15**: Reference to the register R15
* **ID_XMM0**: Reference to the register XMM0
* **ID_XMM1**: Reference to the register XMM1
* **ID_XMM2**: Reference to the register XMM2
* **ID_XMM3**: Reference to the register XMM3
* **ID_XMM4**: Reference to the register XMM4
* **ID_XMM5**: Reference to the register XMM5
* **ID_XMM6**: Reference to the register XMM6
* **ID_XMM7**: Reference to the register XMM7
* **ID_XMM8**: Reference to the register XMM8
* **ID_XMM9**: Reference to the register XMM9
* **ID_XMM10**: Reference to the register XMM10
* **ID_XMM11**: Reference to the register XMM11
* **ID_XMM12**: Reference to the register XMM12
* **ID_XMM13**: Reference to the register XMM13
* **ID_XMM14**: Reference to the register XMM14
* **ID_XMM15**: Reference to the register XMM15
* **ID_AF**: Reference to the flag AF
* **ID_CF**: Reference to the flag CF
* **ID_DF**: Reference to the flag DF
* **ID_IF**: Reference to the flag IF
* **ID_OF**: Reference to the flag OF
* **ID_PF**: Reference to the flag PF
* **ID_SF**: Reference to the flag SP
* **ID_TF**: Reference to the flag TF
* **ID_ZF**: Reference to the flag ZF
* **CB_BEFORE**: Used as argument on the addCallback() function to specify if the callback must be called before the instruction processing.
* **CB_AFTER**: Used as argument on the addCallback() function to specify if the callback must be called after the instruction processing.