**Triton** allows the user to replay a trace. During the execution, it is possible to take a snapshot of the registers and memory states. Then, at each program point, it is possible to restore the previous snapshot. 

**Example**: Imagine a trace with a **LOAD** value, this value is controllable by the user. Then, some operations are applied to this value and at the end the value is verified with a constant. At the compare instruction the formula of the operation applied to the value is built, by assigning a symbolic variable to the input value, it is possible to solve the formula (if it is satisfiable). So, it will be useful to directly inject the model returned by the solver in memory instead of re-run the program.

<p align="center"><img src="http://shell-storm.org/files/triton_snapshot.svg"/></p>

As taking a snapshot of the full memory is not really possible, **Triton** saves all bytes before modification of the memory (**STORE** access) in a list (**ML**) where each item is a tuple **(addr, byte)**. 

When the snapshot must be restored, this list is traversed reversely and all modifications are re-injected in memory like this: 

```ocaml
1. for addr, byte in ML:
2.    *addr = byte
```
