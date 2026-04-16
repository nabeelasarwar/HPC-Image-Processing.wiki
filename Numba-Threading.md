## Overview
Numba is a compiler for Python array and numerical functions that gives you the power to speed up your applications with high performance functions written directly in Python.
Key features of Numba are:
* [on-the-fly code generation](https://numba.readthedocs.io/en/stable/user/jit.html#jit) (at import time or runtime, at the user’s preference)

* native code generation for the CPU (default) and [GPU hardware](https://numba.readthedocs.io/en/stable/cuda/index.html)

* integration with the Python scientific software stack
## Numba Threading
 Numba threading is a built-in library layer that enables parallel execution for CPU-bound tasks in Python by distributing workload across multiple CPU cores. It works with @jit(parallel=True) and @vectorize decorators to automatically parallelize loops, unlocking multi-threading without needing to write C or Cython code. 
