[[Images/CobaltLogo_040.png]]

A **tool** for creating a library back end to domain-specific libraries for matrix-matrix multiplication, N-dimensional tensor contractions, and anything else that multiplies two multi-dimensional objects together on a GPU.

[[Cobalt|CobaltGen]] [[automates|CMake]] the process of:

1. Enumerating what GEMM-like [[problems|Creating-Problems]] an [[application|Code-Example]] seeks to solve.
2. Creating a list of [[solution|How-Many-Solutions?]] candidates for each problem.
3. [[Benchmarking|CobaltBenchmark]] all solutions to determine the fastest.
4. Writing the customized [[library backend|CobaltLib]] consisting of:
  1. GPU kernels, written in [[HIP or OpenCL|Languages]].
  2. Solution [[classes|Languages]], which enqueue the [[kernels|Kernel-Architecture]].
  3. A [[getSolutionForProblem()|CobaltLib]] function which looks up the fastest solution for a problem.



