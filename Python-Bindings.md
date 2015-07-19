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

* **concretizeAllMem()**  
Concretize all memory. This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **concretizeAllReg()**  
Concretize all registers. This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **concretizeMem(integer addr)**  
Concretize a memory. The next assignment to this address will be over the concretization. 
This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **concretizeReg([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Concretize a register. The next assignment on this register will be over the concretization. 
This method must be called before symbolic processing (into a BEFORE_SYMPROC callback).

* **convertExprToSymVar(integer exprId, integer varSize, string comment="")**  
Converts an expression to a new symbolic variable. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails. 

* **convertMemToSymVar(integer memAddr, integer varSize, string comment="")**  
Converts a memory address to a new symbolic variable. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails.

* **convertRegToSymVar([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, integer varSize, string comment="")**  
Converts a register to a new symbolic variable. Returns the [SymbolicVariable](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicVariable) class or None if it fails.

* **disableSnapshot()**  
Disables the snapshot engine. When you have done with the restoreSnapshot() function, you may use this function to improve performance. Then, the snapshot engine will be enable at the next takeSnapshot() call.

* **evaluateAST([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) ast)**  
Convert the SMT abstract syntax tree to a Z3 expression and evaluate it.

* **getFlagValue([IDREF.FLAG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-FLAG) flag)**  
Returns the value of the specified flag.

* **getFullExpression([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) ast)**  
Returns the full backtracked symbolic expression.

* **getMemSymbolicID(integer addr)**  
Returns the memory symbolic reference or UNSET if it is not yet set.

* **getMemValue(integer addr, integer readSize)**  
Returns the current value of the target memory. The read size must be 16, 8, 4, 2 or 1.

* **getModel([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) ast)**  
Returns a dictionary of models. The getModel() function takes an AST returned by the getFullExpression() function. Each item of the dictionary is symbolic variable model.

* **getModels([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) ast, integer limit)**  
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

* **getTaintedExpressions()**  
Returns a list which contains all tainted symbolic expressions.

* **isMemTainted(integer addr)**  
Returns true or false is the memory address is tainted. Mainly used inside a callback function to know if the current register state is tainted. Outside a callback function, this function will always return false.

* **isRegTainted([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg)**  
Returns true or false is the register is tainted. Mainly used inside a callback function to know if the current memory state is tainted. Outside a callback function, this function will always return false.

* **isSnapshotEnabled()**  
Returns true if the snapshot engine is enabled.

* **opcodeToString([IDREF.OPCODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-OPCODE) opcode)**  
Returns a string with the opcode of the instruction.

* **restoreSnapshot()**  
Restores the last snpahost taken. Check the takeSnapshot() function. Note that this function have to execute a new context registers, so `RIP` will be modified and your callback stopped (check the [Pin API](https://software.intel.com/sites/landingpage/pintool/docs/71313/Pin/html/group__CONTEXT__API.html#g4e6408c641479c22918a888d95ca1930)). 

* **runProgram()**  
Starts the binary instrumentation over Pin.

* **setMemValue(integer addr, integer writeSize, integer value)**  
Injects value directly in memory. The address must be a page with the WRITE flag and the writeSize must be a 16, 8, 4, 2 or 1.

* **setRegValue([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) reg, integer value)**  
Injects value directly in the current context register.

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

* **[IDREF.SMT_AST_NODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SMT_AST_NODE)**  
SMT node references.

* **[IDREF.SYMVAR](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYMVAR)**  
Symbolic variable references.

* **[IDREF.SYSCALL](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYSCALL)**  
Syscall references.

* **[IDREF.VERSION](https://github.com/JonathanSalwan/Triton/wiki/IDREF-VERSION)**  
Version references.

# Methods from the smt2lib module

* **bv(integer value, integer size)**  
Returns the smt2-lib 'bv' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(_ bvValue size)`.

* **bvadd([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvadd' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvadd expr1 epxr2)`.

* **bvand([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvand' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvand expr1 epxr2)`.

* **bvashr([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvashr' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). signed (arithmetical) shift right.  
e.g: `(bvashr expr1 epxr2)`.

* **bvfalse()**  
This is an alias on the `(_ bv0 1)` smt2-lib expression.

* **bvlshr([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'lshr' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). unsigned (logical) shift right.  
e.g: `(lshr expr1 epxr2)`.

* **bvmul([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvmul' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvmul expr1 expr2)`.

* **bvnand([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvnand' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvnand expr1 expr2)`.

* **bvneg([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'bvneg' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvneg expr1)`.

* **bvnor([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvnor' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvnor expr1 expr2)`.

* **bvnot([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'bvnot' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvnot expr1)`.

* **bvor([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvor' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvor expr1 expr2)`.

* **bvror(integer displacement, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr)**  
Returns the smt2-lib 'rotate_right' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). The displacement must be a concretization constant.   
e.g: `((_ rotate_right displacement) expr)`.

* **bvrol(integer displacement, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr)**  
Returns the smt2-lib 'rotate_left' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). The displacement must be a concretization constant.   
e.g: `((_ rotate_left displacement) expr)`.

* **bvsdiv([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsdiv' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvsdiv means signed division.  
e.g: `(bvsdiv expr1 epxr2)`.

* **bvsge([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsge' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvsge means signed greater or equal.  
e.g: `(bvsge expr1 epxr2)`.

* **bvsgt([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsgt' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvsgt means signed greater than.  
e.g: `(bvsgt expr1 epxr2)`.

* **bvshl([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvshl' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvshl expr1 expr2)`.

* **bvsle([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsle' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvsle means signed less or equal.  
e.g: `(bvsle expr1 epxr2)`.

* **bvslt([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvslt' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvslt means signed less than.  
e.g: `(bvslt expr1 epxr2)`.

* **bvsmod([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsmod' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). signed modulo.  
e.g: `(bvsmod expr1 expr2)`.

* **bvsrem([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsrem' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). signed reminder.  
e.g: `(bvsrem expr1 expr2)`.

* **bvsub([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvsub' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvsub expr1 epxr2)`.

* **bvtrue()**  
This is an alias on the `(_ bv1 1)` smt2-lib expression.

* **bvudiv([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvudiv' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvudiv means unsigned division.  
e.g: `(bvudiv expr1 epxr2)`.

* **bvuge([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvuge' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvuge means unsigned greater or equal.  
e.g: `(bvuge expr1 epxr2)`.

* **bvugt([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvugt' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvugt means unsigned greater than.  
e.g: `(bvugt expr1 epxr2)`.

* **bvule([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvule' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvule means unsigned less or equal.  
e.g: `(bvule expr1 epxr2)`.

* **bvult([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvult' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). bvult means unsigned less than.  
e.g: `(bvult expr1 epxr2)`.

* **bvurem([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvurem' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode). unsigned reminder.  
e.g: `(bvurem expr1 expr2)`.

* **bvxnor([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvxnor' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvxnor expr1 expr2)`.

* **bvxor([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'bvxor' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(bvxor expr1 epxr2)`.

* **compound([[SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr ...])**  
Returns the compound node as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).

* **distinct([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'distinct' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(distinct expr1 epxr2)`.

* **equal([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr2)**  
Returns the smt2-lib 'equal' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(= expr1 epxr2)`.

* **extract(integer high, integer low, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'extract' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `((_ extract high low) expr1)`.

* **ite([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) ifExpr, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) thenExpr, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) elseExpr)**  
Returns the smt2-lib 'ite' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(ite ifExpr thenExpr elseExpr)`.

* **smtAssert([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'assert' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `(assert expr1)`.

* **string(string s)**  
Returns a 'string' node as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).
 
* **sx(integer sizeExt, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'sx' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `((_ sign_extend sizeExt) expr1)`.

* **variable(string s)**  
Returns a 'variable' node as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).

* **zx(integer sizeExt, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) expr1)**  
Returns the smt2-lib 'zx' syntax as [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode).  
e.g: `((_ zero_extend sizeExt) expr1)`.