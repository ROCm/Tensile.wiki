# Tensile Benchmarking is written in Python3
The benchmarking module, Tensile.py is written in Python3. The python scripts write solution, kernels, cmake files and all other C/C++ files used for benchmarking. Please note that Tensile is not compatible with Python2.

# Tensile Library
The Tensile API, Tensile.h, is confined to C89 so that it will be usable by most software. The code behind the API is allowed to be c++11.

# Device Languages
The device languages Tensile supports for the gpu kernels is

 - OpenCL&nbsp;1.2
 - HIP
 - AMD GCN Assembly
   - gfx803
   - gfx900