After generating a [[Problems.xml|Creating-Problems]] file, run the benchmarking tool in a build directory:
```sh
tensile benchmark --backend opencl/hip --problems-path /path/to/problems --solutions-path /path/for/writing/solution/benchmarks
```
if you installed Tensile into your executable PATH or
```sh
python /path/to/source/TensileGen/Tensile.py benchmark [same parameters]
```
if you didn't install Tensile. If you're on Windows, you may need to specify full paths. Run `tensile benchmark --help` for more options.

The benchmark will do the following:

1. TensileGenBenchmark.py reads in all the "\*.xml" files in the problems directory.
2. For each problem, it generates all the solution candidates (using SolutionCandidateGenerator.py) which should be benchmarked; see [[How-Many-Solutions]] to learn how many solutions will be generated.
3. The script writes out all the kernel files, solution files, other benchmark files (which create problems and solutions for the benchmark) and a CMake file which tells the TensileBenchmark executable which additional source files it needs.
4. CMake will then build TensileBenchmark with all the generated source files.
5. The TensileBenchmark executable will then run; it will write multiple SolutionBenchmarkTimes.xml files to the solutions directory recording how fast each solution is for respective problems.

Note - If you're benchmarking many problems (which we do have to do for generating a full BLAS backend), TensileBenchmark may run out of memory. If this is the case, you'll need to split up your benchmarking into smaller groups of problems.
