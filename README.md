# Parallel Merge Sort

![Language C](https://img.shields.io/badge/Language-C-A8B9CC?style=flat-square&logo=c&logoColor=white)
![Parallelism MPI](https://img.shields.io/badge/Parallelism-MPI-6850A1?style=flat-square)
![Build Make](https://img.shields.io/badge/Build-Make-555555?style=flat-square)

## Overview

Three merge sort implementations in C for comparing sequential, distributed, and
hybrid sorting on integer arrays.

## Use cases

Use the executables as a small parallel performance lab. Vary array size, input
order, and MPI rank count to see where communication and the final merge offset
the work saved by sorting chunks in parallel. The two standalone programs let
you compare the effect of switching algorithms for small subarrays.

## Quick start

Requires a C compiler, Make, and an MPI implementation such as Open MPI with
`mpicc` and `mpirun` on `PATH`. The benchmark also requires Python 3.

From the repository root, build all three executables. The `COMMON_HDR=` override
keeps the headers out of the compiler command, which is required on Apple Clang.

```bash
make COMMON_HDR=
```

To build the two standalone variants without MPI, run
`make COMMON_HDR= sequential hybrid_sort`.

## Usage

Pass the array size and input mode as positional arguments. The defaults are
`1000000` and `0`. Mode `0` generates random data, `1` generates sorted data,
and `2` generates reverse-sorted data. For MPI, use a positive array size divisible
by the number of processes so each rank can sort an equal chunk.

```bash
./sequential 1000000 0
mpirun -np 4 ./mpi_sort 1000000 0
./hybrid_sort 1000000 0
```

Each program prints its measured sort time in seconds. Use `make clean` to remove
the executables.

## How it works

- **Sequential.** [Merge sort](src/merge.c) recursively splits an array and
  merges the sorted halves on one process.
- **Hybrid.** The same split-and-merge strategy switches to insertion sort
  when a subarray contains 32 elements or fewer.
- **MPI.** Rank 0 owns the input and scatters equal chunks with `MPI_Scatter`.
  Each rank sorts its chunk locally, `MPI_Gather` returns the sorted chunks
  to rank 0, and rank 0 merges adjacent runs in passes of increasing size.

## Benchmark

```bash
python3 test.py
```

The script runs each variant 100 times on arrays of one million random integers.
It reports average times and speedups relative to the sequential variant. The MPI
timer measures wall time including data exchange, while the standalone programs
measure CPU time. Interpret the printed speedups with that timing difference in
mind.

## Project structure

| Path | Purpose |
| --- | --- |
| [`src/sequential.c`](src/sequential.c), [`src/mpi_sort.c`](src/mpi_sort.c), [`src/hybrid_sort.c`](src/hybrid_sort.c) | Executable entry points |
| [`src/merge.c`](src/merge.c) and [`src/utils.c`](src/utils.c) | Sorting routines and input generation |
| [`Makefile`](Makefile) | Build and cleanup targets |
| [`test.py`](test.py) | Timing benchmark |
| [`LICENSE`](LICENSE) | Project license |
