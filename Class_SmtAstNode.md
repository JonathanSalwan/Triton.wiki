### Description of the SmtAstNode class

This class represents each node of the [SMT](http://smtlib.cs.uiowa.edu/)'s [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree). Check this [page](https://github.com/JonathanSalwan/Triton/wiki/SMT2-LIB-Representation) for more information about SMT representation.

### Methods of the SmtAstNode class

* **getChilds()** (lits of [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode))  
Returns the list of the childs.

* **getKind()** ([IDREF.SMT_AST_NODE](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SMT_AST_NODE))  
Returns the kind of the node.  
e.g: `bvadd`

* **getValue()** (integer or string, it depends of the kind)  
Returns the value of the node. For example if the kind of the node is `decimal`, the value is an integer.

* **setChild(integer index, [SmtAstNode](https://github.com/JonathanSalwan/Triton/wiki/Class_SmtAstNode) node)**  
Sets a new node into a child position.

### Examples

```python
# Node information

[IN]  node = bvadd(bv(1, 8), bvxor(bv(10, 8), bv(20, 8)))
[IN]  print type(node)
[OUT] <type 'SmtAstNode'>

[IN]  print node
[OUT] (bvadd (_ bv1 8) (bvxor (_ bv10 8) (_ bv20 8)))

[IN]  subchild = node.getChilds()[1].getChilds()[0]
[IN]  print subchild
[OUT] (_ bv10 8)

[IN]  print subchild.getChilds()[0].getValue()
[OUT] 10
[IN]  print subchild.getChilds()[1].getValue()
[OUT] 8

# Node modification

[IN]  node = bvadd(bv(1, 8), bvxor(bv(10, 8), bv(20, 8)))
[IN]  print node
[OUT] (bvadd (_ bv1 8) (bvxor (_ bv10 8) (_ bv20 8)))

[IN]  node.setChild(0, bv(1234, 8))
[IN]  print node
[OUT] (bvadd (_ bv1234 8) (bvxor (_ bv10 8) (_ bv20 8)))
```