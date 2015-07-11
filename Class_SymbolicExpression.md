### Description of the SymbolicExpression class

This class represents the symbolic expression of an instruction. An expression is structured as `<id> = <ast>`. For example, a symbolic expression of an **ADD** instruction look like this:

```
Instruction:  add rax, rdx
Expression:   #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
```

Check this [page](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation) for more information about SMT representation.

### Attributes of the SymbolicExpression class

* **getAst()**  
Return the SMT expression as AST.  
e.g: `(bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))`

* **getComment()**  
Returns the comment of the expression as string.

* **getId()**  
Returns the id of the expression as integer.  
e.g: `41`

* **isTainted()**  
Returns true or false if the expression is tainted.
