### Attributes of the SymbolicVariable class

* **getComment()**  
Returns the comment of the symbolic variable as string.  
e.g: `my awesome comment`

* **getConcreteValue()**  
Returns the concrete value as integer.

* **getId()**  
Returns the id of the symbolic variable as integer.  
e.g: `2`

* **getKind()**   
Returns the kind of the symbolic variable as [IDREF.SYMVAR](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYMVAR).  
e.g: `IDREF.SYMVAR.REG`

* **getKindValue()**  
Returns the kind value of the symbolic variable  
e.g1: if kind == IDREF.SYMVAR.REG then kindValue == `IDREF.REG`  
e.g2: if kind == IDREF.SYMVAR.MEM then kindValue == `memory address`  
e.g3: if kind == IDREF.SYMVAR.UNDEF then kindValue == `0`  

* **getName()**  
Returns the name of the symbolic variable as string.  
e.g: `SymVar_2`

* **getSize()**  
Returns the size of the symbolic variable as integer.  
e.g: `64`

* **hasConcreteValue()**  
Returns true of false if the variable contains a concrete value.  
e.g: `true`
