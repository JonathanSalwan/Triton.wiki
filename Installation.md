**Triton**'s dependencies:

* Pin `2.14-71313`
* Z3 `4.4.0`
* Python `2.7`
* libboost_filesystem
* boost `1.58`
* cmake


**Triton** is straightforward to install, download the Pin framework, go to the pintool directory, `git clone` the **Triton** project and use `cmake`.

## Linux

On Linux you must use a Kernel version `3.x` not `4.x`. This is a well-known issue on the last version of Pin. We hope that this bug will be fixed in the next Pin version.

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