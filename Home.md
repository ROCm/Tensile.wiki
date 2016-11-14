A **tool** for creating a benchmark-driven backend library for GEMMs, GEMM-like problems (such as batched GEMM), N-dimensional tensor contractions, and anything else that multiplies two multi-dimensional objects together on a GPU.

Overview for creating a custom TensileLib backend library for your application:

1. Enumerate what GEMM-like problems your application seeks to solve; see [[Creating Problems|Creating-Problems]].
2. Run [[TensileBenchmark|TensileBenchmark]] to produce a list of [[candidate solutions|How-Many-Solutions]] and benchmark them. 
3. Add the [[TensileLib|TensileLib]] library to your application's CMake target; doing so will have [[TensileGenBackend|TensileGen]] write the customized library backend, based on your benchmark results. The library will consist of:
  - GPU kernels, written in [[HIP or OpenCL|Languages]].
  - Solution classes which enqueue the [[kernels|Kernel-Architecture]].
  - A [[getSolutionForProblem()|TensileLib]] function which looks up the fastest solution for a problem.

See the step by step [[Walkthrough Example|Walkthrough-Example]] for a tutorial.


