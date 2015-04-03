Triton is used via Python bindings. In this section we will post some helpers which show how to use its API.

### Start/Stop analysis from a symbol

Start the symbolic analysis from the 'check' function and dump the trace and stats at the end of the execution. The symbolic execution stop when the 'check' function returns.

```
import triton

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    triton.startAnalysis('check')

    # Dump the symbolic trace at the end of the execution
    triton.dumpTrace(True)

    # Dump some statistics at the end of the execution
    triton.dumpStats(True)

    # Run the instrumentation - Never returns
    triton.runProgram()
```

### Start/Stop analysis from addresses

Instead of use symbol like the previous one, we can start and stop the symbolic execution at specific addresses. 

```
import triton

if __name__ == '__main__':

    # Start the symbolic analysis from the 0x40056d to 0x4005c9
    triton.startAnalysisFromAddr(0x40056d)
    triton.stopAnalysisFromAddr(0x4005c9)

    # Dump the symbolic trace at the end of the execution
    triton.dumpTrace(True)

    # Dump some statistics at the end of the execution
    triton.dumpStats(True)

    # Run the instrumentation - Never returns
    triton.runProgram()
```

### Taint/Untaint registers when an address is executed

With the following tool, when the address 0x40058e is executed, the registers RAX, RBX is taitend and the register RCX is untainted.

```
from triton import *

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Taint the RAX and RBX registers when the address 0x40058e is executed
    taintRegFromAddr(0x40058e, [ID_RAX, ID_RBX])

    # Untaint the RCX register when the address 0x40058e is executed
    untaintRegFromAddr(0x40058e, [ID_RCX])

    # Dump the symbolic trace at the end of the execution
    dumpTrace(True)

    # Run the instrumentation - Never returns
    runProgram()
```