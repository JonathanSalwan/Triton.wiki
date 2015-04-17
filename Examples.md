Triton can only be used via its Python bindings over the Pin framework. All "Triton" tools must be developed in Python and sent to the Pin binary as argument:

`$ pin -t ./triton.so -script your_tool.py -- target_binary.elf64`

### Start/Stop analysis from a symbol

Start the symbolic analysis from the 'check' function and dump the trace and stats at the end of the execution. The symbolic execution stop when the 'check' function returns.

```python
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

```python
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

```python
from triton import *

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Taint the RAX and RBX registers when the address 0x40058e is executed
    taintRegFromAddr(0x40058e, [IDREF.REG.RAX, IDREF.REG.RBX])

    # Untaint the RCX register when the address 0x40058e is executed
    untaintRegFromAddr(0x40058e, [IDREF.REG.RCX])

    # Dump the symbolic trace at the end of the execution
    dumpTrace(True)

    # Run the instrumentation - Never returns
    runProgram()
```

### Add callback before/after instruction processing

We can add a callback which will be called before and/or after each instruction processing. The argument of the callback is the [Instruction](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) class.

```python
# A callback must be a function with one argument. 
# This argument is a class and contains all information
def my_callback_before(instruction):
    print 'TID (%d) %#x %s' %(instruction.threadId, 
                              instruction.address, 
                              instruction.assembly)

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Add a callback.
    # CB_BEFORE: Add the callback before the instruction processing
    # CB_AFTER: Add the callback after the instruction processing
    addCallback(my_callback_before, CB_BEFORE)

    # Run the instrumentation - Never returns
    runProgram()
```

### Taint runtime memory

Taint memory at runtime.

```python
# 0x40058b: movzx eax, byte ptr [rax]
#
# When the instruction located in 0x40058b is executed, 
# we taint the memory that RAX holds.
def cbefore(instruction):
    if instruction.address == 0x40058b:
        rax = getRegValue(IDREF.REG.RAX)
        taintMem(rax)

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Add the callback before instruction processing.
    addCallback(cbefore, CB_BEFORE)

    # Run the instrumentation - Never returns
    runProgram()
```

### Display the symbolic expression trace inside a callback

At each instruction executed, display its symbolic expressions.

```python
def my_callback_after(instruction):
    print '%#x: %s' %(instruction.address, instruction.assembly)
    for se in instruction.symbolicElements:
        print '\t -> ', se.expression
    print

if __name__ == '__main__':
    startAnalysisFromSymbol('check')
    addCallback(my_callback_after, CB_AFTER)
    runProgram()
```

The result of this trace look like this:

```
 [...]
 0x4005ab: movsx eax, al
          ->  #49 = ((_ sign_extend 24) ((_ extract 7 0) #48))
 0x4005ae: cmp ecx, eax
          ->  #50 = (bvsub #38 ((_ extract 31 0) #49))
          ->  #51 = (assert (= (_ bv16 32) (bvand (_ bv16 32) (bvxor #50 (bvxor #38 ((_ extract 31 0) 49))))))
          ->  #52 = (assert (bvult #50 #38))
          ->  #53 = (assert (= ((_ extract 31 31) (bvand (bvxor #38 (bvnot ((_ extract 31 0) #49))) (bvxor #38 50))) (_ bv1 1)))
          ->  #54 = (assert (= (parity_flag ((_ extract 7 0) #50)) (_ bv0 1)))
          ->  #55 = (assert (= ((_ extract 31 31) #50) (_ bv1 1)))
          ->  #56 = (assert (= #50 (_ bv0 32)))
[...]
```