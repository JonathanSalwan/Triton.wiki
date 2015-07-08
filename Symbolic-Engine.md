## Description

**Triton** contains an internal dynamic symbolic execution engine. This engine maintains a symbolic states of registers and part of memory at each program point. 

The symbolic engine maintains:

* a table of symbolic registers states
* a map of symbolic memory states
* a global set of all symbolic references

During the execution, according to the instruction semantics, the table of symbolic registers states is updated at each instruction executed. This table is modeled by a correspondence of **⟨rid → φ<sub>x</sub>⟩** for each register where **rid ∈ ℕ** represents the unique register reference and **φ<sub>x∈ℕ</sub>** represent the unique symbolic expression reference and the link to its [SMT graph](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation#ast-representation). In other words, at each program point, all registers points on its symbolic expression which represent the last semantics of the assignment. 

Example:
```
 Step |   Register   |  Instruction |    Set of symbolic expressions
------+--------------+--------------+------------------------------------
 init | eax = UNSET  |  None        | Empty set
 1    | eax = φ1     |  mov eax, 0  | {φ1 = 0}
 2    | eax = φ2     |  inc eax     | {φ1 = 0, φ2 = φ1 + 1}
 3    | eax = φ3     |  add eax, 5  | {φ1 = 0, φ2 = φ1 + 1, φ3 = φ2 + 5}
```

As registers, **Triton** maintains a symbolic states of part of memory. This is modeled by a correspondence of **⟨addr → φ<sub>x</sub>⟩** for each address where **addr ∈ ℕ** represents the address of the memory and **φ<sub>x∈ℕ</sub>** represent the unique symbolic expression reference.

Example:
```
 Step |   Register   |  Memory  | Instruction | Set of Symbolic Expressions
------+--------------+----------+-------------+----------------------------
 1    | eax = φ1     | n/a      | mov eax, 0  | {φ1 = 0}
 2    | n/a          | sp = φ2  | push eax    | {φ1 = 0, φ2 = φ1}
 ...  | ...          | ...      | ...         | ...
 10   | ebx = φ3     | n/a      | pop ebx     | {φ1 = 0, φ2 = φ1, φ3 = φ2}
```

Based on this process, we know that **ebx = eax = 0**.

There also exist an important point, if there is no previous symbolic reference of a register or part of memory when the instruction is processed, **Triton** builds the expression with the concretization of the value and assigns the expression to a new symbolic reference. This allow us to start the analysis everywhere.