Once you have run [[TensileBenchmark]] and have the solution benchmark data, you're ready to add TensileLib to your application in CMake:

```CMake
add_tensile_lib(TensileLib_NAME
  SOLUTIONS /path/to/solutions
  BACKEND opencl/hip )
target_link_library( YourApplication TensileLib_NAME )
```

The `add_tensile_lib` command will cause CMake to build your custom Tensile library as follows:

1. TensileGenBackend.py reads in all the benchmark "\*.xml" files in the solutions directory and reads in all the problem-solution-pairs (PSPs) which consist of a problem, a solution candidate and the benchmark time.
2. The PSPs are stored into a hierarchical data structure to organize data by device, problem description and problem size.
3. The script SolutionSelectionWriter.py determines the fastest solution for each problem, then writes a hierarchy of solution selection logic (to implement the `getSolution(problem)` API) which looks like:
  1. `getSolution_Top(problem)` - match which device the problem targets
  2. `getSolution_Device( problem )` - determine which ExactMatch (involves every part of a problem description except for the sizes of the tensor dimensions) the problem targets
  3. `getSolution_Device_ExactMatch( problem )` - determine which solution is best for the problem size.
4. The scripts also writes out the kernels and solutions which are actually used by the library backend, and a CMake script which specifies that the library has to be built with all these generated files.
5. CMake builds TensileLib_NAME.lib.
