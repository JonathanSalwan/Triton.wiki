**Triton**'s dependencies:

* Pin `2.14-71313`
* Z3 `4.3.1`
* Python `2.7`
* libboost

**Triton** is straightforward to install, download the Pin framework, go to the pintool directory, `git clone` the **Triton** project and use `cmake`.

## Linux

```
$ cd pin-2.14-71313-gcc.4.4.7-linux/source/tools/
$ git clone https://github.com/JonathanSalwan/Triton.git
$ cd Triton
$ mkdir build
$ cd build
$ cmake ..
$ make
$ cd ..
$ ./triton ./examples/callback_after.py ./samples/ir_test_suite/ir
```
