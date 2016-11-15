CMake can be used to build the Tensile kernels in your own project. Tensile provides a `add_tensile_lib` function, which can be called like so:

```
find_package(Tensile)
add_tensile_lib(MyTensileLib
    PROBLEMS ${Tensile_DIR_PROBLEMS}
    SOLUTIONS ${Tensile_DIR_SOLUTIONS}
    BACKEND ${Tensile_BACKEND}
    ENABLE_LOGGER
)
```

This will create a `MyTensileLib` target that can be linked into the user's library or executable. The options to `add_tensile_lib` function are:

- `BACKEND` - Valid values are `HIP` or `OpenCL_1.2`. This will set the backend which Tensile will generate kernels for.
- `ENABLE_LOGGER` - Activate the logger; this slows down performance (because almost every API call writes to a file) but is helpful if you want extra profiling data.
- `EXCLUDE_FROM_ALL` - This excludes the target from the all target in CMake.
- `OPTIMIZE_BETA` - when true, it will write specific kernels for beta=0 which is slightly (un-noticeably) faster, but it could double the number of kernels you need.
- `OPTIMIZE_ALPHA` - similar to above, but for when alpha=1.
- `PROBLEMS` - the directory to which the logger will write the Problem.xml files. 
- `SOLUTIONS` - the directory to which Tensile will read the solutions xml files, and will generate source files from the solutions.

