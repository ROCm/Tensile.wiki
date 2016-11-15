Once you have run [[TensileBenchmark]] and have the solution benchmark data, you're ready to add TensileLib to your application in CMake:
CMake can be used to build the Tensile kernels in your own project. Tensile provides a `add_tensile_lib` function, which can be called like so:

```
find_package(Tensile)
add_tensile_lib(MyTensileLib
    PROBLEMS /path/to/problems
    SOLUTIONS /path/to/solutions
    BACKEND hip
    ENABLE_LOGGER )
target_link_library( YourApplication MyTensileLib )
```

This will create a `MyTensileLib` target that can be linked into the user's library or executable. The options to `add_tensile_lib` function are:

- `BACKEND` - Valid values are `HIP` or `OpenCL_1.2`. This will set the backend which Tensile will generate kernels for.
- `ENABLE_LOGGER` - Activate the logger; this slows down performance (because almost every API call writes to a file) but is helpful if you want extra profiling data.
- `EXCLUDE_FROM_ALL` - This excludes the target from the all target in CMake.
- `OPTIMIZE_BETA` - when true, it will write specific kernels for beta=0 which is slightly (un-noticeably) faster, but it could double the number of kernels you need.
- `OPTIMIZE_ALPHA` - similar to above, but for when alpha=1.
- `PROBLEMS` - the directory to which the logger will write the Problem.xml files. 
- `SOLUTIONS` - the directory to which Tensile will read the solutions xml files, and will generate source files from the solutions.


The `add_tensile_lib` command will cause CMake to build your custom Tensile library as follows:

1. TensileGenBackend.py reads in all the benchmark "\*.xml" files in the solutions directory and reads in all the problem-solution-pairs (PSPs) which consist of a problem, a solution candidate and the benchmark time.
2. The PSPs are stored into a hierarchical data structure to organize data by device, problem description and problem size.
3. The script SolutionSelectionWriter.py determines the fastest solution for each problem, then writes a hierarchy of solution selection logic (to implement the `getSolution(problem)` API) which looks like:
  1. `getSolution_Top(problem)` - match which device the problem targets
  2. `getSolution_Device( problem )` - determine which ExactMatch (involves every part of a problem description except for the sizes of the tensor dimensions) the problem targets
  3. `getSolution_Device_ExactMatch( problem )` - determine which solution is best for the problem size.
4. The scripts also writes out the kernels and solutions which are actually used by the library backend, and a CMake script which specifies that the library has to be built with all these generated files.
5. CMake builds TensileLib_NAME.lib.
