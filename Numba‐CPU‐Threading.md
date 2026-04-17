# Numba CPU Threading — Parallel Histogram

## Why Numba?
The serial histogram scans 25 million pixels 
one at a time on a single CPU core. Numba allows 
true parallel execution across all available CPU 
cores simultaneously.

## System Information
- CPU Cores available: 4
- Theoretical maximum speedup: 4x
- Expected realistic speedup: 2.5x - 3x

## Why Histogram for CPU Threading?
Profiling results showed histogram takes 1.5476 
seconds serially. It is a reduction operation —
each pixel is counted independently making it 
embarrassingly parallel. No pixel depends on 
another pixel's result.

## Implementation

### Key Concepts Used
1. @njit(parallel=True) — tells Numba to compile 
   the function to fast machine code and enable 
   parallel execution across all CPU cores

2. prange — parallel range, splits loop iterations 
   across all available CPU cores automatically

3. Race Condition — discovered during implementation.
   When multiple cores update the same memory 
   location simultaneously, results become incorrect.
   Example:
   Core 1 reads  histogram[72] = 500
   Core 2 reads  histogram[72] = 500
   Core 1 writes histogram[72] = 501
   Core 2 writes histogram[72] = 501
   Correct answer should be 502, so it was an overwrite issue i.e. when multiple cores try to update the same histogram bin at the same time they sometimes overwrite each other.

4. Fix Applied — gave each core its own private 
   histogram, then combined results at the end.
   This is called "thread local storage" pattern
   and is a standard solution to race conditions
   in parallel programming. In code, I replaced the section:
<img width="834" height="267" alt="image" src="https://github.com/user-attachments/assets/5a1500b6-263a-4019-a789-e4e28036c801" />
To this: 
<img width="828" height="737" alt="image" src="https://github.com/user-attachments/assets/1f3b9938-7b89-44fd-a37b-38e11238e011" />



## Results

### Timing Comparison
| Version | Time (seconds) |
|---------|---------------|
| Serial Histogram | 1.5476 |
| Parallel Histogram (Numba) | 0.3591 |
| **Speedup** | **4.31x faster** |
| Cores Used | 4 |

### Verification
Both serial and parallel histograms produced 
identical results after race condition fix —
confirming correctness of parallel implementation.

## Issues Faced

### Issue 1 — Silent Crash
Script ran but produced no output or saved files.
Resolution: Used 2>&1 flag to capture hidden errors
and reveal actual output.

### Issue 2 — Race Condition
Verification failed on first implementation.
Multiple cores writing to same memory location
caused incorrect counts.
Resolution: Implemented thread local histograms —
each core writes to its own private array, 
results combined after all cores finish.

## Key Learning
Race conditions are one of the most common bugs 
in parallel programming. The solution (thread 
local storage) is a standard HPC pattern used 
in real world parallel systems.
