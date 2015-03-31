Below, the install's command line:

```
$ cd pin-2.14-71313-gcc.4.4.7-linux/source/tools/
$ git clone git@github.com:JonathanSalwan/Triton.git
$ cd Triton
$ make
$ ../../../pin -t ./triton.so -script ./examples/test.py -- ./samples/crackmes/crackme_xor elite
```