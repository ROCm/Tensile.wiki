The Tensile build process has been instrumented with CMake; it comes pre-setup to automate the process, however it also allows for users to override options, which will be explain below.

"Unresolved External Symbol" - On several of the build steps, the first time your try and build a particular target (TensileBenchmark or TensileLib), the compiler will complain about an unresolved external symbols; the second time you try to build that target it will build fine. The reason is because for some of the build steps Tensile's python code generate source files and generates cmake files specifying which generated source files need to be added to the target; this happens the first time you build the target. The second time your build the target, CMake loads in the generated cmake file, then it knows all the generated source files it needs to fully build the target.

The CMake setup for Tensile includes the following options:
- Tensile\_BACKEND - "HIP" or "OpenCL\_1.2"
- Tensile\_ENABLE\_LOGGER - Activate the logger in TensileLib; this slows down performance (because almost every API call writes to a file) but is helpful if you want extra profiling data.
- Tensile\_OPTIMIZE\_BETA - when true, it will write specific kernels for beta=0 which is slightly (un-noticeably) faster, but it could double the number of kernels you need.
- Tensile\_OPTIMIZE\_ALPHA - similar to above, but for when alpha=1.
- Tensile\_DIR\_PROBLEMS - the directory to which the clients will write their Problem.xml files, and the directory from which the TensileGen python scripts will read the Problem.xml files (see Usage-2 below). 
- Tensile\_DIR\_SOLUTIONS - the directory to which the TensileBenchmark will write its benchmark data, and it's the directory from which the GobaltGen python scripts will read the solution benchmark times (see Usage-4 below).
