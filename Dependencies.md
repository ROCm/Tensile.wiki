# CMake
- CMake 3.13

# Required Dependencies
#### (One time only)
* Ubuntu: `sudo apt install python3 python3-yaml libomp-dev libboost-program-options-dev libboost-filesystem-dev libtinfo-dev`

# Optional Dependency
* Ubuntu: `sudo apt install llvm-6.0-dev` if you're using the YAML backend`
* Ubuntu: `sudo apt install libmsgpack-dev` if you're using the msgpack backend`
# Compilers
- For Tensile\_BACKEND = HIP (hcc and hip-clang both supported)
  - Public ROCm
- Untested OpenCL1.2 support