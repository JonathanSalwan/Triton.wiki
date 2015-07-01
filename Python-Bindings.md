Here are all methods and constants exported over the Python bindings.

# Table of contents

* [Methods from the Triton module](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings#methods-from-the-triton-module)
* [Constants from the Triton module](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings#constants-from-the-triton-module)
* [Methods from the smt2lib module](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings#methods-from-the-smt2lib-module)

# Methods from the Triton module
* **addCallback(function, [IDREF.CALLBACK](https://github.com/JonathanSalwan/Triton/wiki/IDREF-CALLBACK) type)**  
Adds a callback before or after each instruction executed. All code executed inside a callback function is executed during the instrumentation.

* **checkReadAccess(integer addr)**  
Checks whether the memory page which contains this address has a read access protection. Returns true or false.

* **checkWriteAccess(integer addr)**  
Checks whether the memory page which contains this address has a write access protection. Returns true or false.

* **concretizeMem(integer addr)**  
Concretize a memory. The next assignment to this address will be over the concretization. 
This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **concretizeReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Concretize a register. The next assignment on this register will be over the concretization. 
This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **convertExprToSymVar(integer exprId, integer varSize, string comment="")**  
Converts an expression to a new symbolic variable. varSize must be 16, 8, 4, 2 or 1. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails. 

* **convertMemToSymVar(integer memAddr, integer varSize, string comment="")**  
Converts a memory address to a new symbolic variable. varSize must be 16, 8, 4, 2 or 1. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails.

* **convertRegToSymVar([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, integer varSize, string comment="")**  
Converts a register to a new symbolic variable. varSize must be 16, 8, 4, 2 or 1. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails.

* **disableSnapshot()**  
Disables the snapshot engine. When you have done with the restoreSnapshot() function, you may use this function to improve performance. Then, the snapshot engine will be enable at the next takeSnapshot() call.

* **getBacktrackedSymExpr(integer SEId)**  
Returns the backtracked symbolic expression string from a symbolic expression id.

* **getFlagValue([IDREF.FLAG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-FLAG) flag)**  
Returns the value of the specified flag.

* **getMemSymbolicID(integer addr)**  
Returns the memory symbolic reference or UNSET if it is not yet set.

* **getMemValue(integer addr, integer readSize)**  
Returns the current value of the target memory. The read size must be 16, 8, 4, 2 or 1.

* **getModel(string expr)**  
Returns a dictionary of models. The getModel() function takes an expression returned by the getBacktrackedSymExpr() function. Each item of the dictionary is symbolic variable model.

* **getModels(string expr, integer limit)**  
Similar to the `getModel()` function but returns all possible models of an expression. The `limit` attribute is the limit of models returned. This attribute must be greater than 1.

* **getPathConstraints()**  
Returns the list of Path Constraints (PC) as a list of symbolic expression ID. e.g: [3, 12, 33] where 3, 12 and 33 are the IDs of three symbolic expressions of branches.

* **getRegName([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns the register name.

* **getRegSymbolicID([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns the register symbolic reference or UNSET if it is not yet set.

* **getRegValue([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns the current value of the register.

* **getRegs()**  
Returns returns a dictionary of concrete value and symbolic expression for each flag and register.

* **getStats()**  
Returns a dictionary of statistics of the execution.

* **getSymExpr(integer SEId)**  
Returns a [SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression) class corresponding to the symbolic expression ID.

* **getSymExprs()**  
Returns a list of [SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression) class corresponding to all symbolic expressions.

* **getSymVar(integer symVarId | string symVarName)**  
Returns a [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class corresponding to the symbolic variable ID or the symbolic variable name.

* **getSymVarSize(integer symVarId | string symVarName)**  
Returns the size (in byte) corresponding to the symbolic variable ID or the symbolic variable name.

* **getSymVars()**  
Returns all [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) classes in a list.

* **getSyscallArgument([IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL) std, integer argNum)**  
Gets the value of the argument of the system call to be executed in the current context.
It is a user's responsibility to make sure that the current context and the current memory content represent the state of a system call before execution.

* **getSyscallNumber([IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL) std)**  
Gets the number (ID) of the system call to be executed in the current context.
It is a user's responsibility to make sure that the current context represents the state of a system call before execution.

* **getSyscallReturn([IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL) std)**  
Gets the return value of the system call which has just returned with the current context.
It is a user's responsibility to make sure that the current context represents the state of a system call after execution.

* **isMemTainted(integer addr)**  
Returns true or false is the memory address is tainted. Mainly used inside a callback function to know if the current register state is tainted. Outside a callback function, this function will always return false.

* **isRegTainted([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns true or false is the register is tainted. Mainly used inside a callback function to know if the current memory state is tainted. Outside a callback function, this function will always return false.

* **isSnapshotEnable()**  
Returns true if the snapshot engine is enable.

* **opcodeToString([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE) opcode)**  
Returns a string with the opcode of the instruction.

* **restoreSnapshot()**  
Restores the last snpahost taken. Check the takeSnapshot() function.

* **runProgram()**  
Starts the binary instrumentation over Pin.

* **saveTrace(string file)**  
Saves the symbolic trace in the specified file.

* **setMemValue(integer addr, integer writeSize, integer value)**  
Injects value directly in memory. The address must be a page with the WRITE flag and the writeSize must be a 16, 8, 4, 2 or 1.

* **setRegValue([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, integer value)**  
Injects value directly in the current context register. Note that this function have to execute a new context registers, so `RIP` will be modified and your callback stopped (check the [Pin API](https://software.intel.com/sites/landingpage/pintool/docs/71313/Pin/html/group__CONTEXT__API.html#g4e6408c641479c22918a888d95ca1930)). 

* **startAnalysisFromAddr(integer addr)**  
Starts the symbolic execution at a specific address.

* **startAnalysisFromOffset(integer offset)**  
Starts the symbolic execution at a specific offset in the binary.

* **startAnalysisFromSymbol(string symbol)**  
Starts the symbolic execution at a specific symbol.

* **stopAnalysisFromAddr(integer addr)**  
Stops the symbolic execution at a specific address.

* **stopAnalysisFromOffset(integer offset)**  
Stops the symbolic execution at a specific offset in the binary.

* **syscallToString([IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL) std, [IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL) sysNumber)**  
Returns the syscall name as string from the syscall number.

* **taintMem(integer addr)**  
Taints the memory address.

* **taintMemFromAddr(integer addr, [addr1, addr2, ...])**  
Taints the memory address when an address is executed.

* **taintReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Taints the register.

* **taintRegFromAddr(integer addr, [[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, ...])**  
Taints registers when an address is executed.

* **takeSnapshot()**  
Creates a snaphost at this program point.

* **untaintMem(integer addr)**  
Untaints the memory address.

* **untaintMemFromAddr(integer addr, [addr1, addr2, ...])**  
Untaints the memory address when an address is executed.

* **untaintReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Untaints the register.

* **untaintRegFromAddr(integer addr, [[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, ...])**  
Untaints registers when an address is executed.

# Constants from the Triton module

* **[IDREF.CALLBACK](https://github.com/JonathanSalwan/Triton/wiki/IDREF-CALLBACK)**  
Callback references.

* **[IDREF.CPUSIZE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-CPUSIZE)**  
CPU size references.

* **[IDREF.FLAG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-FLAG)**  
Flags references.

* **[IDREF.MISC](https://github.com/JonathanSalwan/Triton/wiki/IDREF-MISC)**  
Miscellaneous references.

* **[IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE)**  
Opcodes references.

* **[IDREF.OPCODE_CATEGORY](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE_CATEGORY)**  
Opcodes category references.

* **[IDREF.OPERAND](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPERAND)**  
Operand type references.

* **[IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG)**  
Registers references.

* **[IDREF.SYMVAR](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYMVAR)**  
Symbolic variable references.

* **[IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL)**  
Syscall references.

* **[IDREF.VERSION](https://github.com/JonathanSalwan/Triton/wiki/IDREF-VERSION)**  
Version references.

# Methods from the smt2lib module

* **concat(string expr1, string expr2)**  
Returns the smt2-lib 'concat' syntax as string.  
e.g: `(concat expr1 expr2)`.

* **bv(integer value, integer size)**  
Returns the smt2-lib 'bv' syntax as string.  
e.g: `(_ bvValue size)`.

* **bvadd(string expr1, string expr2)**  
Returns the smt2-lib 'bvadd' syntax as string.  
e.g: `(bvadd expr1 epxr2)`.

* **bvand(string expr1, string expr2)**  
Returns the smt2-lib 'bvand' syntax as string.  
e.g: `(bvand expr1 epxr2)`.

* **bvashr(string expr1, string expr2)**  
Returns the smt2-lib 'bvashr' syntax as string. signed (arithmetical) shift right.  
e.g: `(bvashr expr1 epxr2)`.

* **bvfalse()**  
This is an alias on the `(_ bv0 1)` smt2-lib expression.

* **bvlshr(string expr1, string expr2)**  
Returns the smt2-lib 'lshr' syntax as string. unsigned (logical) shift right.  
e.g: `(lshr expr1 epxr2)`.

* **bvmul(string expr1, string expr2)**  
Returns the smt2-lib 'bvmul' syntax as string.  
e.g: `(bvmul expr1 expr2)`.

* **bvnand(string expr1, string expr2)**  
Returns the smt2-lib 'bvnand' syntax as string.  
e.g: `(bvnand expr1 expr2)`.

* **bvneg(string expr1)**  
Returns the smt2-lib 'bvneg' syntax as string.  
e.g: `(bvneg expr1)`.

* **bvnor(string expr1)**  
Returns the smt2-lib 'bvnor' syntax as string.  
e.g: `(bvnor expr1)`.

* **bvnot(string expr1)**  
Returns the smt2-lib 'bvnot' syntax as string.  
e.g: `(bvnot expr1)`.

* **bvor(string expr1, string expr2)**  
Returns the smt2-lib 'bvor' syntax as string.  
e.g: `(bvor expr1 expr2)`.

* **bvror(string expr, string displacement)**  
Returns the smt2-lib 'rotate_right' syntax as string. The displacement must be a concretization constant.   
e.g: `((_ rotate_right displacement) expr)`.

* **bvrol(string expr, string displacement)**  
Returns the smt2-lib 'rotate_left' syntax as string. The displacement must be a concretization constant.   
e.g: `((_ rotate_left displacement) expr)`.

* **bvsdiv(string expr1, string expr2)**  
Returns the smt2-lib 'bvsdiv' syntax as string. bvsdiv means signed division.  
e.g: `(bvsdiv expr1 epxr2)`.

* **bvsge(string expr1, string expr2)**  
Returns the smt2-lib 'bvsge' syntax as string. bvsge means signed greater or equal.  
e.g: `(bvsge expr1 epxr2)`.

* **bvsgt(string expr1, string expr2)**  
Returns the smt2-lib 'bvsgt' syntax as string. bvsgt means signed greater than.  
e.g: `(bvsgt expr1 epxr2)`.

* **bvshl(string expr1, string expr2)**  
Returns the smt2-lib 'bvshl' syntax as string.  
e.g: `(bvshl expr1 expr2)`.

* **bvsle(string expr1, string expr2)**  
Returns the smt2-lib 'bvsle' syntax as string. bvsle means signed less or equal.  
e.g: `(bvsle expr1 epxr2)`.

* **bvslt(string expr1, string expr2)**  
Returns the smt2-lib 'bvslt' syntax as string. bvslt means signed less than.  
e.g: `(bvslt expr1 epxr2)`.

* **bvsmod(string expr1, string expr2)**  
Returns the smt2-lib 'bvsmod' syntax as string. signed modulo.  
e.g: `(bvsmod expr1 expr2)`.

* **bvsrem(string expr1, string expr2)**  
Returns the smt2-lib 'bvsrem' syntax as string. signed reminder.  
e.g: `(bvsrem expr1 expr2)`.

* **bvsub(string expr1, string expr2)**  
Returns the smt2-lib 'bvsub' syntax as string.  
e.g: `(bvsub expr1 epxr2)`.

* **bvtrue()**  
This is an alias on the `(_ bv1 1)` smt2-lib expression.

* **bvudiv(string expr1, string expr2)**  
Returns the smt2-lib 'bvudiv' syntax as string. bvudiv means unsigned division.  
e.g: `(bvudiv expr1 epxr2)`.

* **bvuge(string expr1, string expr2)**  
Returns the smt2-lib 'bvuge' syntax as string. bvuge means unsigned greater or equal.  
e.g: `(bvuge expr1 epxr2)`.

* **bvugt(string expr1, string expr2)**  
Returns the smt2-lib 'bvugt' syntax as string. bvugt means unsigned greater than.  
e.g: `(bvugt expr1 epxr2)`.

* **bvule(string expr1, string expr2)**  
Returns the smt2-lib 'bvule' syntax as string. bvule means unsigned less or equal.  
e.g: `(bvule expr1 epxr2)`.

* **bvult(string expr1, string expr2)**  
Returns the smt2-lib 'bvult' syntax as string. bvult means unsigned less than.  
e.g: `(bvult expr1 epxr2)`.

* **bvurem(string expr1, string expr2)**  
Returns the smt2-lib 'bvurem' syntax as string. unsigned reminder.  
e.g: `(bvurem expr1 expr2)`.

* **bvxnor(string expr1, string expr2)**  
Returns the smt2-lib 'bvxnor' syntax as string.  
e.g: `(bvxnor expr1 expr2)`.

* **bvxor(string expr1, string expr2)**  
Returns the smt2-lib 'bvxor' syntax as string.  
e.g: `(bvxor expr1 epxr2)`.

* **display(string expr1)**  
Returns the smt2-lib 'display' syntax as string.  
e.g: `(display expr1)`.

* **equal(string expr1, string expr2)**  
Returns the smt2-lib 'equal' syntax as string.  
e.g: `(= expr1 epxr2)`.

* **extract(integer regSize)**  
Returns the smt2-lib 'extract' syntax as string. regSize must be 1, 2, 4 or 8.  
e.g with regSize = 1 -> `(_ extract 7 0)`.

* **extract(integer regSize, string expr1)**  
Returns the smt2-lib 'extract' syntax as string. regSize must be 1, 2, 4 or 8.  
e.g with regSize = 1 -> `((_ extract 7 0) expr1)`.

* **extract(integer high, integer low)**  
Returns the smt2-lib 'extract' syntax as string.  
e.g: `(_ extract high low)`.

* **extract(integer high, integer low, string expr1)**  
Returns the smt2-lib 'extract' syntax as string.  
e.g: `((_ extract high low) expr1)`.

* **ite(string expr1, string thenExpr, string elseExpr)**  
Returns the smt2-lib 'ite' syntax as string.  
e.g: `(ite expr1 thenExpr elseExpr)`.

* **simplify(string expr1)**  
Returns the smt2-lib 'simplify' syntax as string.  
e.g: `(simplify expr1)`.

* **smtAssert(string expr1)**  
Returns the smt2-lib 'assert' syntax as string.  
e.g: `(assert expr1)`.

* **sx(string expr1, integer sizeExt)**  
Returns the smt2-lib 'sx' syntax as string.  
e.g: `((_ sign_extend sizeExt) expr1)`.

* **zx(string expr1, integer sizeExt)**  
Returns the smt2-lib 'zx' syntax as string.  
e.g: `((_ zero_extend sizeExt) expr1)`.