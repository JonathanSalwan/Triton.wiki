## Description

Taint analysis is used to know at each program point what part of memory or register are controllable by the user input.

There is three kinds of taint granularity but an infinite number of ways to implement taint analysis:

- over-approximation
- perfect-approximation
- under-approximation

**Triton** uses an over-approximation and we will describe why.

## Over-approximation

With an over-approximation, we lost precision and may provide lots of false positives. 

Example:

```asm
mov ax, 0x1122                ; RAX is untainted
mov al, byte ptr [user_input] ; RAX is tainted
cmp ah, 0x99                  ; can we control this comparison ?
```

If we ask to the taint engine if we can control the comparison, it will say YES because RAX is tagged has tainted but this is false. Actually, `RAX[63..8]` is not tainted but `RAX[7..0]` is.

The only advantages of an over-approximation are:

- Easy to implement
- No cost of time
- No cost of RAM

Now, this method is destructive in a big program and totally useless for an analyst. An analyst wants precisions even if this is not all possibilities. Then, another important point is why an analyst may want to know if a register is tainted?

In exploit development, what the user wants in reality is knowing if the register is controllable by himself and know what values can hold this register. Answering to this question only with the taint analysis is pretty hard because a lot of instructions have an influence on the value that can hold a register. (Path conditions, arithmetic operations, ...)

So, our personal reflection about this is: **How can we gain time without losing precision?**

Symbolic execution offers us the possibility to answer at the question "what value can hold a register?" but applying a symbolic execution and asking a model at each program point to know if a register is controllable or not is pretty expensive. Therefore, we use an over-approximation to fix the loss of time and if a register is tainted, we ask a model for the precision.

Example:

Imagine this 16b register `[x-x-x---x-xx-x-x]` where 'x' are bits that the user can control and '-' bits that the user can't control. This state of register is setup like that due to arithmetic operations but may be something else with a different input value. In this case, it's not useful to know what bits are controllable by the user because they will probably change with another input value. So, in this case, using a perfect-approximation or an under-approximation is not useful. What we want is only know what values can hold this register according to the input.

That's why Triton uses symbolic execution for precision and over-approximated tainting to know if we can ask a model to the SMT solver.

## Engine

The taint engine is modeled as a table where each entry is the state representation of a register with the **TAINTED** or the **!TAINTED** flag.

According to the instruction semantics, this table is updated at each program point during the execution.

About the part of memory tainted, **Triton** maintains a vector of addresses which represents all tainted addresses. According to the instruction semantics (STORE, LOAD), this vector is updated at each program point during the execution.

According to the [API](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings), an user is able to set and unset at each program point the taint's status of a register or part of memory.