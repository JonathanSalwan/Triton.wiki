* **IDREF.CALLBACK.AFTER**  
Defines a callback after the instruction processing. At this point the instruction has been executed. This callback receives the [instruction class](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) as argument.

* **IDREF.CALLBACK.BEFORE**  
Defines a callback before the instruction processing. At this point, the IR and data flow were been setup. This callback receives the [instruction class](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) as argument.

* **IDREF.CALLBACK.BEFORE_SYMPROC**  
Defines a callback before the symbolic processing. Mainly used to setup and control the data flow. This callback receives the [instruction class](https://github.com/JonathanSalwan/Triton/wiki/Class_Instruction) as argument.

* **IDREF.CALLBACK.FINI**  
Define a callback at the end of the execution. This callback receives any argument.

* **IDREF.CALLBACK.ROUTINE_ENTRY**  
Define a callback at the entry of a specified routine. This callback receives a ThreadId as unique argument.

* **IDREF.CALLBACK.ROUTINE_EXIT**  
Define a callback at the exit of a specified routine. This callback receives a ThreadId as unique argument.

* **IDREF.CALLBACK.SIGNALS**  
Define a callback when a signal occurs. This callback receives a ThreadId as first argument and a SignalId as second argument.

* **IDREF.CALLBACK.SYSCALL_ENTRY**  
Define a callback before each syscall processing.

* **IDREF.CALLBACK.SYSCALL_EXIT**  
Define a callback after each syscall processing.