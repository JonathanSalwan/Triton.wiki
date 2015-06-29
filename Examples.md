Triton can only be used via its Python bindings over the Pin framework. All Triton tools must be developed in Python and sent to the Pin binary as argument:

`$ ./triton your_tool.py your_target_binary.elf64`

# Table of contents

* [Start and Stop analysis from a symbol](https://github.com/JonathanSalwan/Triton/wiki/Examples#start-and-stop-analysis-from-a-symbol)
* [Start and Stop analysis from addresses](https://github.com/JonathanSalwan/Triton/wiki/Examples#start-and-stop-analysis-from-addresses)
* [Taint and Untaint registers when an address is executed](https://github.com/JonathanSalwan/Triton/wiki/Examples#taint-and-untaint-registers-when-an-address-is-executed)
* [Add callback before and after instruction processing]
(https://github.com/JonathanSalwan/Triton/wiki/Examples#add-callback-before-and-after-instruction-processing)
* [Taint runtime memory](https://github.com/JonathanSalwan/Triton/wiki/Examples#taint-runtime-memory)
* [Taint the argv arguments at the main function](https://github.com/JonathanSalwan/Triton/wiki/Examples#taint-the-argv-arguments-at-the-main-function)
* [Display the symbolic expression trace inside a callback](https://github.com/JonathanSalwan/Triton/wiki/Examples#display-the-symbolic-expression-trace-inside-a-callback)
* [Display statistics at the end of the execution](https://github.com/JonathanSalwan/Triton/wiki/Examples#display-statistics-at-the-end-of-the-execution)
* [Get a model of a symbolic expression](https://github.com/JonathanSalwan/Triton/wiki/Examples#get-a-model-of-a-symbolic-expression)
* [Inject model in memory and use snapshot](https://github.com/JonathanSalwan/Triton/wiki/Examples#inject-model-in-memory-and-use-snapshot)
* [Syscall callback](https://github.com/JonathanSalwan/Triton/wiki/Examples#syscall-callback)
* [Routine callback](https://github.com/JonathanSalwan/Triton/wiki/Examples#routine-callback)

# Start and Stop analysis from a symbol

Start the symbolic analysis from the 'check' function and dump the trace and stats at the end of the execution. The symbolic execution stop when the 'check' function returns.

```python
import triton


def fini():
    triton.saveTrace('trace.log')


if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    triton.startAnalysisFromSymbol('check')

    # When the instruction is over, call the fini function
    triton.addCallback(fini, triton.IDREF.CALLBACK.FINI)
    
    # Run the instrumentation - Never returns
    triton.runProgram()
```

# Start and Stop analysis from addresses

Instead of use symbol like the previous one, we can start and stop the symbolic execution at specific addresses. 

```python
import triton


def fini():
    triton.saveTrace('trace.log')


if __name__ == '__main__':

    # Start the symbolic analysis from the 0x40056d to 0x4005c9
    triton.startAnalysisFromAddr(0x40056d)
    triton.stopAnalysisFromAddr(0x4005c9)

    # When the instruction is over, call the fini function
    triton.addCallback(fini, triton.IDREF.CALLBACK.FINI)

    # Run the instrumentation - Never returns
    triton.runProgram()
```

# Taint and Untaint registers when an address is executed

With the following tool, when the address 0x40058e is executed, the registers RAX, RBX is taitend and the register RCX is untainted.

```python
from triton import *


def fini():
    triton.saveTrace('trace.log')


if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Taint the RAX and RBX registers when the address 0x40058e is executed
    taintRegFromAddr(0x40058e, [IDREF.REG.RAX, IDREF.REG.RBX])

    # Untaint the RCX register when the address 0x40058e is executed
    untaintRegFromAddr(0x40058e, [IDREF.REG.RCX])

    # When the instruction is over, call the fini function
    addCallback(fini, IDREF.CALLBACK.FINI)

    # Run the instrumentation - Never returns
    runProgram()
```

# Add callback before and after instruction processing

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
    addCallback(my_callback_before, IDREF.CALLBACK.BEFORE)

    # Run the instrumentation - Never returns
    runProgram()
```

# Taint runtime memory

Taint memory at runtime.

```python
# 0x40058b: movzx eax, byte ptr [rax]
#
# When the instruction located in 0x40058b is executed, 
# we taint the memory that RAX holds.
def cbeforeSymProc(instruction):
    if instruction.address == 0x40058b:
        rax = getRegValue(IDREF.REG.RAX)
        taintMem(rax)

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    # Add the callback before instruction processing.
    addCallback(cbeforeSymProc, IDREF.CALLBACK.BEFORE_SYMPROC)

    # Run the instrumentation - Never returns
    runProgram()
```

# Taint the argv arguments at the main function

```python
def mainAnalysis(threadId):

    rdi = getRegValue(IDREF.REG.RDI) # argc
    rsi = getRegValue(IDREF.REG.RSI) # argv

    while rdi != 0:
        argv = getMemValue(rsi + ((rdi-1) * 8), 8)
        offset = 0
        while getMemValue(argv + offset, 1) != 0x00:
            taintMem(argv + offset)
            offset += 1
        print '[+] %03d bytes tainted from the argv[%d] (%#x) pointer' %(offset, rdi-1, argv)
        rdi -= 1

    return
```

# Display the symbolic expression trace inside a callback

At each instruction executed, display its symbolic expressions.

```python
def my_callback_after(instruction):
    print '%#x: %s' %(instruction.address, instruction.assembly)
    for se in instruction.symbolicExpressions:
        print '\t -> ', se.expression
    print

if __name__ == '__main__':
    startAnalysisFromSymbol('check')
    addCallback(my_callback_after, IDREF.CALLBACK.AFTER)
    runProgram()
```

The result of this trace look like this:

```
 [...]
0x4005ab: movsx eax, al
         ->  #49 = ((_ sign_extend 24) ((_ extract 7 0) #48))
0x4005ae: cmp ecx, eax
         ->  #50 = (bvsub ((_ extract 31 0) #38) ((_ extract 31 0) #49))
         ->  #51 = (ite (= (_ bv16 32) (bvand (_ bv16 32) (bvxor #50 (bvxor ((_ extract 31 0) #38) ((_ extract 31 0) #49))))) (_ bv1 1) (_ bv0 1))
         ->  #52 = (ite (bvult #50 ((_ extract 31 0) #38)) (_ bv1 1) (_ bv0 1))
         ->  #53 = (ite (= ((_ extract 31 31) (bvand (bvxor ((_ extract 31 0) #38) (bvnot ((_ extract 31 0) #49))) (bvxor ((_ extract 31 0) #38) #50))) (_ bv1 1)) (_ bv1 1) (_ bv0 1))
         ->  #54 = (ite (= (parity_flag ((_ extract 7 0) #50)) (_ bv0 1)) (_ bv1 1) (_ bv0 1))
         ->  #55 = (ite (= ((_ extract 31 31) #50) (_ bv1 1)) (_ bv1 1) (_ bv0 1))
         ->  #56 = (ite (= #50 (_ bv0 32)) (_ bv1 1) (_ bv0 1))
[...]
```

# Display statistics at the end of the execution

```python
from triton import *


def fini():
    stats = getStats()
    print 'Number of branches:              %d' %(stats['branches'])
    print 'Number of expressions:           %d' %(stats['expressions'])
    print 'Number of unknown expression:    %d' %(stats['unknownExpr'])
    print 'Time of the execution:           %d' %(stats['time'])


if __name__ == '__main__':

    # Start the symbolic analysis from the 'main' function
    startAnalysisFromSymbol('main')

    # Dump stats at the end of the execution
    addCallback(fini, IDREF.CALLBACK.FINI)

    # Run the instrumentation - Never returns
    runProgram()
```

# Get a model of a symbolic expression

```python
import smt2lib
from   triton import *

# $ ../../../pin -t ./triton.so -script ./examples/get_model.py -- ./samples/crackmes/crackme_xor elite
# {'SymVar_0': "0x65, 'e'"}
# {'SymVar_1': "0x6c, 'l'"}
# {'SymVar_2': "0x69, 'i'"}
# {'SymVar_3': "0x74, 't'"}
# {'SymVar_4': "0x65, 'e'"}
# Win
# $

# 0x40058b: movzx eax, byte ptr [rax]
#
# When the instruction located in 0x40058b is executed, 
# we taint the memory that RAX holds.
def cbeforeSymProc(instruction):

    if instruction.address == 0x40058b:
        rax = getRegValue(IDREF.REG.RAX)
        taintMem(rax)


# 0x4005ae: cmp ecx, eax
def cafter(instruction):

    if instruction.address == 0x4005ae:
        zfId = getRegSymbolicID(IDREF.FLAG.ZF)
        zfExpr = getBacktrackedSymExpr(zfId)
        expr = smt2lib.smtAssert(smt2lib.equal(zfExpr, smt2lib.bvtrue())) # (assert (= zf True))
        print {k: "0x%x, '%c'" % (v, v) for k, v in getModel(expr).items()}


if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    addCallback(cbeforeSymProc, IDREF.CALLBACK.BEFORE_SYMPROC)
    addCallback(cafter, IDREF.CALLBACK.AFTER)

    # Run the instrumentation - Never returns
    runProgram()
```

# Inject model in memory and use snapshot

```python
# $ ../../../pin -t ./triton.so -script ./examples/inject_model_with_snapshot.py -- ./samples/crackmes/crackme_xor a
# [+] Take a snapshot at the prologue of the function
# [+] Still not the good password. Restore snapshot.
# [+] Inject the character 'e' in memory
# [+] Still not the good password. Restore snapshot.
# [+] Inject the character 'e' in memory
# [+] Inject the character 'l' in memory
# [+] Still not the good password. Restore snapshot.
# [+] Inject the character 'e' in memory
# [+] Inject the character 'l' in memory
# [+] Inject the character 'i' in memory
# [+] Still not the good password. Restore snapshot.
# [+] Inject the character 'e' in memory
# [+] Inject the character 'l' in memory
# [+] Inject the character 'i' in memory
# [+] Inject the character 't' in memory
# [+] Still not the good password. Restore snapshot.
# [+] Inject the character 'e' in memory
# [+] Inject the character 'l' in memory
# [+] Inject the character 'i' in memory
# [+] Inject the character 't' in memory
# [+] Inject the character 'e' in memory
# [+] Good password found!
# Win
# [+] Analysis done!

from    triton import *
import  smt2lib

password  = dict()
symVarMem = None

def csym(instruction):
    # 0x40058b: movzx eax, byte ptr [rax]
    if instruction.address == 0x40058b:
        global symVarMem
        symVarMem = getRegValue(IDREF.REG.RAX)
    return

def cafter(instruction):

    # 0x40058b: movzx eax, byte ptr [rax]
    if instruction.address == 0x40058b:
        convertRegToSymVar(IDREF.REG.RAX, 4)

    # 0x4005ae: cmp ecx, eax
    if instruction.address == 0x4005ae:
        zfId    = getRegSymbolicID(IDREF.FLAG.ZF)
        zfExpr  = getBacktrackedSymExpr(zfId)
        expr    = smt2lib.smtAssert(smt2lib.equal(zfExpr, smt2lib.bvtrue())) # (assert (= zf True))
        models  = getModel(expr)
        global password
        for k, v in models.items():
            password.update({symVarMem: v})

    return

def cbefore(instruction):

    # Prologue of the function
    global snapshot
    if instruction.address == 0x40056d and isSnapshotEnable() == False:
        takeSnapshot()
        print '[+] Take a snapshot at the prologue of the function'
        return

    # 0x40058b: movzx eax, byte ptr [rax]
    if instruction.address == 0x40058b:
        rax = getRegValue(IDREF.REG.RAX)
        if rax in password:
            setMemValue(rax, 1, password[rax])
            print '[+] Inject the character \'%c\' in memory' %(chr(password[rax]))

    # Epilogue of the function
    if instruction.address == 0x4005c8:
        rax = getRegValue(IDREF.REG.RAX)
        # The function returns 0 if the password is valid
        # So, we restore the snapshot until this function
        # returns something else than 0.
        if rax != 0:
            print '[+] Still not the good password. Restore snapshot.'
            restoreSnapshot()
        else:
            print '[+] Good password found!'
            disableSnapshot()
        return
    return

def fini():
    print '[+] Analysis done!'

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('check')

    addCallback(cafter,         IDREF.CALLBACK.AFTER)
    addCallback(cbefore,        IDREF.CALLBACK.BEFORE)
    addCallback(csym,           IDREF.CALLBACK.BEFORE_SYMPROC)
    addCallback(fini,           IDREF.CALLBACK.FINI)

    # Run the instrumentation - Never returns
    runProgram()
```

# Syscall callback

Catch all syscalls and display the arguments of sys_write.

```python
from triton import *

def my_callback_syscall_entry(threadId, std):

    print '-> Syscall Entry: %s' %(syscallToString(std, getSyscallNumber(std)))

    if getSyscallNumber(std) == IDREF.SYSCALL.LINUX_64.WRITE:
        arg0 = getSyscallArgument(std, 0)
        arg1 = getSyscallArgument(std, 1)
        arg2 = getSyscallArgument(std, 2)
        print '   sys_write(%x, %x, %x)' %(arg0, arg1, arg2)

def my_callback_syscall_exit(threadId, std):
    print '<- Syscall return %x' %(getSyscallReturn(std))

if __name__ == '__main__':

    # Start the symbolic analysis from the 'check' function
    startAnalysisFromSymbol('main')

    addCallback(my_callback_syscall_entry,  IDREF.CALLBACK.SYSCALL_ENTRY)
    addCallback(my_callback_syscall_exit,   IDREF.CALLBACK.SYSCALL_EXIT)

    # Run the instrumentation - Never returns
    runProgram()
```

The result look like this:

```
$ ../../../pin -t ./triton.so -script examples/callback_syscall.py  -- ./samples/crackmes/crackme_xor a
-> Syscall Entry: fstat
<- Syscall return 0
-> Syscall Entry: mmap
<- Syscall return 7fb7f06e1000
-> Syscall Entry: write
   sys_write(1, 7fb7f06e1000, 6)
loose
<- Syscall return 6
```

# Routine callback

```python
from triton import *

def mallocEntry(threadId):
    sizeAllocated = getRegValue(IDREF.REG.RDI)
    print '-> malloc(%#x)' %(sizeAllocated)


def mallocExit(threadId):
    ptrAllocated = getRegValue(IDREF.REG.RAX)
    print '<- %#x' %(ptrAllocated)


if __name__ == '__main__':

    # Start the symbolic analysis from the 'main' function
    startAnalysisFromSymbol('main')

    # Add a callback.
    addCallback(mallocEntry, IDREF.CALLBACK.ROUTINE_ENTRY, "malloc")
    addCallback(mallocExit, IDREF.CALLBACK.ROUTINE_EXIT, "malloc")

    # Run the instrumentation - Never returns
    runProgram()
```

```
$ ../../../pin -t ./triton.so -script examples/callback_routine.py  -- ./samples/vulns/testSuite
-> malloc(0x20)
<- 0x8fc010
-> malloc(0x20)
<- 0x8fc040
-> malloc(0x20)
<- 0x8fc010
```