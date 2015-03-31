Triton is used via Python bindings. In this section we will post some helpers which show how to use its API.

**Helper 1**: Start the symbolic analysis from the 'check' function and dump the trace and stats at the end of the execution.

```
import triton

if __name__ == '__main__':
    triton.startAnalysis('check')
    triton.dumpTrace(True)
    triton.dumpStats(True)
    triton.runProgram()
```