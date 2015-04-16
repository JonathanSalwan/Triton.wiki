### Description of the SymbolicElement class

This class represents the symbolic expression of an instruction. An expression is structured as `<destination> = <source>`. For example, a symbolic expression of an **ADD** instruction look like this:

```
Instruction:  add rax, rdx
Expression:   #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
```

As all expressions in Triton are on [SSA form](http://en.wikipedia.org/wiki/Static_single_assignment_form), the id **#41** is the new expression of the **RAX** register, the id **#40** is the previous expression of the **RAX** register and the id **#39** is the previous expression of the **RDX** register.

An [Instruction](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) can contain several expressions (SymbolicElement). For example, the previous `add rax, rdx` instruction contains 7 expressions: 1 **ADD** semantics and 6 flags (**AF**, **CF**, **OF**, **PF**, **SF** and **ZF**) semantics where each flag is stored in a new SymbolicElement class.

```
Instruction: add rax, rdx
Expressions: #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
             #42 = (assert (= (_ bv16 64) (bvand (_ bv16 64) (bvxor #41 (bvxor ((_ extract 63 0) #40) ((_ extract 63 0) #39))))))
             #43 = (assert (bvult #41 ((_ extract 63 0) #40)))
             #44 = (assert (= ((_ extract 63 63) (bvand (bvxor ((_ extract 63 0) #40) (bvnot ((_ extract 63 0) #39))) (bvxor ((_ extract 63 0) #40) #41))) (_ bv1 1)))
             #45 = (assert (= (parity_flag ((_ extract 7 0) #41)) (_ bv0 1)))
             #46 = (assert (= ((_ extract 63 63) #41) (_ bv1 1)))
             #47 = (assert (= #41 (_ bv0 64)))
```

### Attributes of the SymbolicElement class

* **destination** (string)  
The destination of the expression.  
e.g: `#41` 

* **expression** (string)  
The full expression.  
e.g: `#41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))`

* **id** (integer)  
The id of the expression. It is basically the source.  
e.g: `41`

* **isTainted** (bool)  
Returns true or false if the expression is tainted.

* **source** (string)  
The source of the expression.  
e.g: `(bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))`

