[[Images/CobaltLogo_040.png]]

&tau;ensil&Sigma;

A **tool** for creating a benchmark-driven backend library for GEMMs, GEMM-like problems (such as batched GEMM), N-dimensional tensor contractions, and anything else that multiplies two multi-dimensional objects together on a GPU.

Walkthrough for creating a custom CobaltLib backend library for your application:

1. Enumerate what GEMM-like problems your application seeks to solve; see [[Creating Problems|Creating-Problems]].
2. Build the [[CobaltBenchmark|CobaltBenchmark]] target (automated with [[CMake|CMake]]); doing so will have [[CobaltGenBenchmark|CobaltGen]] create a list of [[solution candidates|How-Many-Solutions]] to be included in the benchmark.
3. Run [[CobaltBenchmark|CobaltBenchmark]] to produce a list of solution benchmark times.
4. Build the [[CobaltLib|CobaltLib]] target (automated with [[CMake|CMake]]); doing so will have [[CobaltGenBackend|CobaltGen]] write the customized library backend, consisting of:
  - GPU kernels, written in [[HIP or OpenCL|Languages]].
  - Solution classes which enqueue the [[kernels|Kernel-Architecture]].
  - A [[getSolutionForProblem()|CobaltLib]] function which looks up the fastest solution for a problem.



