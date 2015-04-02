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