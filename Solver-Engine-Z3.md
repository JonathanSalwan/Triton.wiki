# Description
The Solver Engine is the interface between the SMT solver and **Triton** itself.
The requests are sent to the SMT solver as a SMT2-LIB string.
This string looks like a manually crafted SMT2-LIB script.

**Example:**
```lisp
; Declaration of the theory
(set-logic QF_AUFBV)

; Utility function
(define-fun parity ((x!1 (_ BitVec 8))) (_ BitVec 1)
  ; x ^= x >> 4;
  ; v &= 0xf;
  ; return (0x6996 >> v) & 1;

  ((_ extract 0 0)
    (bvlshr
       (_ bv27030 16)
       ((_ zero_extend 8)
        (bvand
          (bvxor
            x!1
            (bvlshr x!1 (_ bv4 8)))
          (_ bv15 8)))))
)

; Declaration of the free variables
(declare-fun SymVar_0 () (_ BitVec 8))

; Formula
(assert (= (ite ...)))
```

## [Python API](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings)
**Triton**'s Python API define the `getModel` function to send a request and fetch a list of solution for each
variable of the formula.
If the returned list is empty, it means that the SMT solver failed to find any solution.
The reasons must be that there is either no solution for the formula (UNSAT) or the SMT
solver reached its limit (UNKNOW). Otherwise, a dictionary of model(s) is send to the user where each entry is a valid value of a symbolic variable.

```python
{SymVar_0: 97, SymVar_1: 123, SymVar_2: 90}
```

## Limits
Currently, **Triton** handle only the [Z3 theorem prover](https://github.com/Z3Prover/z3) but
any SMT solver that can parse SMT2-LIB script could be linked to **Triton** with little effort.