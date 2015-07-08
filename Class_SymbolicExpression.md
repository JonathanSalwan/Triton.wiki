### Description of the SymbolicExpression class

This class represents the symbolic expression of an instruction. An expression is structured as `<id> = <ast>`. For example, a symbolic expression of an **ADD** instruction look like this:

```
Instruction:  add rax, rdx
Expression:   #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
```

Check this [page](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation) for more information about SMT representation.

### Attributes of the SymbolicExpression class

* **ast** ([SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode))  
The full expression as AST.  
e.g: `(bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))`

* **comment** (string)  
The comment of the expression.  

* **id** (integer)  
The id of the expression. It is basically the source.  
e.g: `41`

* **isTainted** (bool)  
Returns true or false if the expression is tainted.
