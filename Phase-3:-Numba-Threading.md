## Overview
Numba is a compiler for Python array and numerical functions that gives you the power to speed up your applications with high performance functions written directly in Python.
Key features of Numba are:
* [on-the-fly code generation](https://numba.readthedocs.io/en/stable/user/jit.html#jit) (at import time or runtime, at the user’s preference)

* native code generation for the CPU (default) and [GPU hardware](https://numba.readthedocs.io/en/stable/cuda/index.html)

* integration with the Python scientific software stack
## Numba Threading
 Numba threading is a built-in library layer that enables parallel execution for CPU-bound tasks in Python by distributing workload across multiple CPU cores. It works with @jit(parallel=True) and @vectorize decorators to automatically parallelize loops, unlocking multi-threading without needing to write C or Cython code. 
## Why Numba?
The serial histogram scans 25 million pixels one at a time on a single CPU core. Numba allows true parallel execution across all available CPU cores simultaneously.
## System Information
- CPU Cores available: 4 (ran the command "python -c "import os; print('CPU cores:', os.cpu_count())"" in my powershell terminal for this.
- Theoretical maximum speedup: 4x
- Expected realistic speedup: 2.5x - 3x

## Why Histogram for CPU Threading?
Profiling results showed histogram takes 1.2068 seconds serially. It is a reduction operation, each pixel is counted independently makingit embarrassingly parallel. No pixel depends on another pixel's result.