### Description of the SymbolicExpression class

This class represents the symbolic expression of an instruction. An expression is structured as `<destination> = <source>`. For example, a symbolic expression of an **ADD** instruction look like this:

```
Instruction:  add rax, rdx
Expression:   #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
```

Check this [page](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation) for more information about SMT representation.

### Attributes of the SymbolicExpression class

* **comment** (string)  
The comment of the expression.  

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
