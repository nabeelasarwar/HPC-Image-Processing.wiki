# Profiling Results

## Tool Used
Python cProfile module with pstats — built in profiler. Profiling was applied to justify parallelization decisions and identify the most time consuming functions.

## Method
A separate profiler.py script was created to profile only the computation functions, excluding matplotlib display time for clean accurate results.

## Image Profiled
- Size: 6124 x 4083 = 25,008,492 pixels
- Format: Grayscale (single channel)

## Results Table

| Function | Calls | Time (s) | % of Total |
|----------|-------|----------|------------|
| run_sobel (total) | 1 | 2.449 | 65.7% |
| correlate1d (core sobel math) | 4 | 1.235 | 33.1% |
| run_histogram (total) | 1 | 1.281 | 34.3% |
| numpy histogram | 1 | 1.064 | 28.5% |
| variance calculation | 1 | 0.187 | 5.0% |
| Total Computation | - | 3.730 | 100% |

## Key Findings

### Finding 1 — Sobel is the Biggest Bottleneck
correlate1d is the core mathematical operation inside 
the Sobel filter. It runs 4 times (X and Y directions, 
two passes each) and takes 1.235 seconds total.
It processes each of the 25 million pixels 
individually and sequentially.
Conclusion: Move to GPU using CUDA — ideal for 
massive data parallel pixel operations.

### Finding 2 — Histogram is Second Bottleneck  
numpy histogram takes 1.064 seconds scanning all 
25 million pixels to count frequency values.
Conclusion: Parallelize across CPU cores using 
Numba prange threading.

### Finding 3 — Task Parallelism Opportunity
Sobel (2.449s) and Histogram (1.281s) are completely 
independent of each other — neither needs the 
other's result to run. Currently they run one after 
the other (3.730s total).
Conclusion: Running both simultaneously using Task 
Parallelism could reduce total time to approximately 
max(2.449, 1.281) = ~2.449 seconds theoretically.

## Parallelization Decision Summary

| Task | Bottleneck Function | Solution |
|------|-------------------|---------|
| Sobel Edge Detection | correlate1d | CUDA GPU kernels |
| Intensity Histogram | numpy histogram | Numba CPU threading |
| Both tasks | Sequential execution | MPI Task Parallelism |