### Attributes of the SymbolicVariable class

* **concreteValue** (integer)  
The concrete value of the symbolic variable  
e.g: `12345`

* **id** (integer)  
The id of the symbolic variable  
e.g: `2`

* **kind** ([IDREF.SYMVAR](https://github.com/JonathanSalwan/Triton/wiki/IDREF-SYMVAR))  
The kind of the symbolic variable  
e.g: `IDREF.SYMVAR.REG`

* **kindValue** ([IDREF.REG](https://github.com/JonathanSalwan/Triton/wiki/IDREF-REG) or integer)  
The kind value of the symbolic variable  
e.g1: if kind == **IDREF.SYMVAR.REG** then **kindValue** == `IDREF.REG`  
e.g2: if kind == **IDREF.SYMVAR.MEM** then **kindValue** == `memory address`  
e.g3: if kind == **IDREF.SYMVAR.UNDEF** then **kindValue** == `0`  

* **name** (string)  
The name of the symbolic variable  
e.g: `SymVar_2`

* **size** (integer)  
The size of the symbolic variable  
e.g: `8`