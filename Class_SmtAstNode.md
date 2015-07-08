### Description of the SmtAstNode class

This class represents each node of the SMT's AST. Check this [page](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation) for more information about SMT representation.

### Attributes of the SmtAstNode class

* **childs** (lits of [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode))  
The list of the childs.

* **kind** ([IDREF.SMT_AST_NODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SMT_AST_NODE))  
The kind of the node.  
e.g: `bvadd`

* **value** (integer or string, it depends of the kind)  
The value of the node. For example if the kind of the node is `decimal`, the value is an integer.