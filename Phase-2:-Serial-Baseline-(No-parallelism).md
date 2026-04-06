[Serial Baseline](Serial-Baseline)
# Serial Baseline Implementation

## Purpose
Before adding any parallelism, a working serial version 
was built. This serves as:
1. Proof that the algorithm works correctly
2. A timing benchmark to compare all future parallel 
   versions against
##What I did:
- Downloaded a high resolution test image
- Wrote and successfully ran the serial baseline script

## What the Script Does
The script (serial_baseline.py) performs two tasks 
sequentially on a high resolution grayscale image:

### Task A — Sobel Edge Detection
- Applies Sobel filter in X and Y directions
- Combines results to produce edge magnitude
- Highlights boundaries between objects in the image
- Will later be parallelized on GPU using CUDA

### Task B — Intensity Histogram
- Scans all pixels and counts frequency of each 
  brightness value (0-255)
- Calculates mean and variance of pixel intensities
- Will later be parallelized on CPU using Numba threading

## Output
- Grayscale original image
- Sobel edge detection result image
- Intensity histogram bar chart
- Saved output files in /images folder

## Baseline Timing Results
| Task | Time (seconds) |
|------|---------------|
| Sobel Edge Detection | 2.7613 seconds |
| Intensity Histogram | 1.2068 seconds |
| Total Serial Time | 3.9681 seconds |

## [text](url)What I learned:
- A grayscale image is a 2D grid of numbers (0-255 per pixel)
- Sobel Edge Detection finds edges by detecting sudden changes 
  in pixel brightness — requires one calculation per pixel
- Intensity Histogram counts how many pixels have each 
  brightness value (0-255)
- Serial execution means all operations run one at a time 
  on a single core — this is the slow baseline we will improve
- These two tasks (Sobel + Histogram) will later run 
  simultaneously using Task Parallelism

## Key Observation
Both tasks currently run one after the other on a single 
CPU core. The goal of this project is to:
- Run them simultaneously (Task Parallelism)
- Speed up each task internally (Data Parallelism)
- Distribute work across nodes (MPI)

## Issues that i faced:
- pip upgrade warning on installation → resolved by using 
  full path command
- Git push failed due to GitHub email privacy settings → 
  resolved by using GitHub no-reply email
- Branch name mismatch (master vs main) → resolved using 
  git branch -M main