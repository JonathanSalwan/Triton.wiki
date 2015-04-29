## Description

**Triton** contains an internal dynamic symbolic execution engine. This engine maintains a symbolic states of registers and part of memory at each program point. 

The symbolic engine maintains:

* a table of symbolic registers states
* a map of symbolic memory states
* a global set of all symbolic references

During the execution, according to the instruction semantics, the table of symbolic registers states is updated at each instruction executed. This table is modeled by a tuple of **⟨rid, φ<sub>x</sub>⟩** for each register where **rid ∈ ℕ** represents the unique register reference and **φ<sub>x ∈ ℕ</sub>** represent the unique symbolic expression reference. In other words, at each program point, all registers points on its symbolic expression which represent the last semantics of the assignation.