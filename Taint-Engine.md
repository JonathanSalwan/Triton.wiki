The taint engine is modeled as a table where each entry is the state representation of a register with **TAINTED** or **!TAINTED**.

Example:

```
taintRegTable[ID_RAX] = !TAINTED 
taintRegTable[ID_RCX] = TAINTED 
taintRegTable[ID_RDX] = !TAINTED
...
```

According to the instruction semantics, this table is updated at each program point during the execution. Currently, Triton applies an over-approximation of the taint.

About the part of memory tainted, **Triton** maintains a vector of addresses which represents all addresses tainted. According to the instruction semantics (STORE, LOAD), this vector is updated at each program point during the execution.

An user is able to set and unset at each program point the taint's status of a register or part of memory.