Here are all methods exported over the Python bindings.

### Methods from the Triton module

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

