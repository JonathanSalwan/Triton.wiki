### SMT representation

**Triton** doesn't uses an intermediate representation (IR) but converts directly instructions into **SMT-LIB v2.0**. The [SMT-LIB](http://smt-lib.org) is an international initiative aimed at facilitating research and development in Satisfiability Modulo Theories (SMT).

Example:

```
Instruction:  add rax, rdx
Expression:   #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
```

As all expressions in **Triton** are on [SSA form](http://en.wikipedia.org/wiki/Static_single_assignment_form), the id **#41** is the new expression of the **RAX** register, the id **#40** is the previous expression of the **RAX** register and the id **#39** is the previous expression of the **RDX** register.

An [Instruction](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) can contain several expressions ([SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression)). For example, the previous `add rax, rdx` instruction contains 7 expressions: 1 **ADD** semantics and 6 flags (**AF**, **CF**, **OF**, **PF**, **SF** and **ZF**) semantics where each flag is stored in a new [SymbolicExpression](https://github.com/JonathanSalwan/Triton/wiki/Class_SymbolicExpression) class.

```
Instruction: add rax, rdx
Expressions: #41 = (bvadd ((_ extract 63 0) #40) ((_ extract 63 0) #39))
             #42 = (ite (= (_ bv16 64) (bvand (_ bv16 64) (bvxor #41 (bvxor ((_ extract 63 0) #40) ((_ extract 63 0) #39))))) (_ bv1 1) (_ bv0 1))
             #43 = (ite (bvult #41 ((_ extract 63 0) #40)) (_ bv1 1) (_ bv0 1))
             #44 = (ite (= ((_ extract 63 63) (bvand (bvxor ((_ extract 63 0) #40) (bvnot ((_ extract 63 0) #39))) (bvxor ((_ extract 63 0) #40) #41))) (_ bv1 1)) (_ bv1 1) (_ bv0 1))
             #45 = (ite (= (parity_flag ((_ extract 7 0) #41)) (_ bv0 1)) (_ bv1 1) (_ bv0 1))
             #46 = (ite (= ((_ extract 63 63) #41) (_ bv1 1)) (_ bv1 1) (_ bv0 1))
             #47 = (ite (= #41 (_ bv0 64)) (_ bv1 1) (_ bv0 1))
```

**Triton** deals with 64-bits registers (and 128-bits for SSE). It means that it uses the **concat** and **extract** functions when operations are performed on subregister.

Example:

```
.1: mov al, 0xff  -> #193 = (concat ((_ extract 63 8) #191) (_ bv255 8)) 
.2: movsx eax, al -> #195 = ((_ zero_extend 32) ((_ sign_extend 24) ((_ extract 7 0) #193))) 
```

On the line **1**, a new 64bit-vector is created with the concatenation of `rax[63..8]` and the concretization of the `0xff` value.

On the line **2**, according to the AMD64 behavior, if a 32-bit register is written, the CPU clears the 32-bit MSB of the corresponding register. So, in this case, we apply a sign extension from `al` to `eax`, then a zero extension from `eax` to `rax`.

### AST representation

An abstract syntax tree ([AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree)) is a representation of a grammar as tree. **Triton** uses its own SMT representation as AST for all symbolic expressions.

As all SMT expressions are built at runtime, an AST is available at each program point. For example, let assume this set of instructions:

```asm
1. mov al, 1
2. mov cl, 10
3. mov dl, 20
4. xor cl, dl
5. add al, cl
``` 

At the line `5`, the AST of the `al` register look like this:

<p align="center">
<img src="http://shell-storm.org/files/smt_ast.svg"/>
</p>

This AST represents the semantics of the `al` register at the program point `5` from the program point `1`. Note that this AST has been simplified for a better comprehension. The real AST contains some `concat` and `extract` as mentioned in the previous chapter. 

According the [API](https://github.com/JonathanSalwan/Triton/wiki/Python-Bindings) you can build your own AST or modify an AST given by **Triton** and perform some modifications and simplifications before sending it to the solver. Below is an example of an AST construction.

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

### The SMT's grammar slightly modified :)

To manage easiest the subgraphs and to keep a link between registers/memory/instructions and their SMT representations (read this [page](https://github.com/JonathanSalwan/Triton/wiki/Symbolic-Engine) about the links), we have been constraint to modify slightly the grammar of the SMT. Actually, only one kind of node has been added in the grammar. 

We have added a `REFERENCE` node which is a "terminate" node of a graph but contains a reference to a subgraph. Below an example of one "partial" graph linked with two others subgraphs.

<p align="center">
<img src="http://shell-storm.org/files/smt_ast_ref.svg"/>
</p>

If you try to go through the full AST you will fail at the first `reference` node because a `reference` node does not contains child nodes. The only way to jump from a `reference` node to the targeted node is to use the `getSymExpr(refId).ast` function. Then, the `getFullExpression(node)` function builds the real AST which can be then send to the solver. Example:

```python
[IN]  zfId = getRegSymbolicID(IDREF.FLAG.ZF)
[IN]  partialGraph = getSymExpr(zfId).ast
[IN]  print partialGraph
[OUT] (ite (= #89 (_ bv0 32)) (_ bv1 1) (_ bv0 1))

[IN]  fullGraph = getFullExpression(partialGraph)
[IN]  print fullGraph
[OUT] (ite (= (bvsub ((_ extract 31 0) ((_ zero_extend 32) ((_ extract 31 0) ((_ zero_extend 32) (bvxor ((_ extract 31 0) ((_ zero_extend 32) (bvsub ((_ extract 31 0) ((_ zero_extend 32) ((_ sign_extend 24) ((_ extract 7 0) SymVar_0)))) (_ bv1 32)))) (_ bv85 32)))))) ((_ extract 31 0) ((_ zero_extend 32) ((_ sign_extend 24) ((_ extract 7 0) ((_ zero_extend 32) ((_ zero_extend 24) ((_ extract 7 0) (_ bv49 8))))))))) (_ bv0 32)) (_ bv1 1) (_ bv0 1))
```