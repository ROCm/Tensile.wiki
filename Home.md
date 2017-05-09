A **tool** for creating a benchmark-driven backend library for GEMMs, GEMM-like problems (such as batched GEMM), N-dimensional tensor contractions, and anything else that multiplies two multi-dimensional objects together on a GPU.

Overview for creating a custom TensileLib backend library for your application:

1. [[Install|Installation]] Tensile (optional), or at least install the [[PyYAML dependency|Dependencies]] (mandatory).
2. Create a [[benchmark config.yaml|Benchmark-Config]] file.
3. [[Run the benchmark|Benchmark-Protocol]] to produce a [[library logic.yaml|Library-Logic]] file. 
4. Add the [[Tensile library|Tensile.lib]] to your application's CMake target. The Tensile library will be written, compiled and linked to your application at application-compile-time.
   - GPU kernels, written in [[HIP or OpenCL|Languages]].
   - Solution classes which enqueue the [[kernels|Kernel-Architecture]].
   - [[APIs|Tensile.lib]] which call the fastest solution for a problem.

## Quick Example:
```
sudo apt-get install python-yaml
mkdir Tensile
cd Tensile
git clone https://github.com/RadeonOpenCompute/Tensile.git repo
mkdir build
cd build
python ../repo/Tensile/Tensile.py ../repo/Tensile/Configs/rocblas_sgemm.yaml .
```
After 30-40 minutes of benchmarking, Tensile will print out the path to the client you can run.
```
./4_LibraryClient/build/client (this will print out the usage message)
./4_LibraryClient/build/client 0 5760 5760 5760 0
```

