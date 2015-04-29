## Description

**Triton** contains an internal dynamic symbolic execution engine. This engine maintains a symbolic states of registers and part of memory at each program point. 

The symbolic engine maintains:

* a table of symbolic registers states
* a map of symbolic memory states
* a global set of all symbolic references

During the execution, according to the instruction semantics, the table of symbolic registers states is updated. This table is modeled by a set of &langle;ID, &phi&rangle;