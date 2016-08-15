After generating a Problems.xml file, build the target "CobaltBenchmark;" this will cause CobaltGenBenchmark.py to generate the benchmark as follows:

1. CobaltGenBenchmark reads in all the "\*.xml" files in the target directory and reads in all the problems.
2. For each problem, it generates all the solution candidates (using SolutionCandidateGenerator.py) which should be benchmarked; see the section on "how many kernels" to learn about how many will be generated.
3. The script writes out all the kernel files, solution files, other benchmark files (which create problems and solutions for the benchmark) and a cmake file which tells the CobaltBenchmark executable which additional source files it needs.
4. CMake will then build CobaltBenchmark (may have to build twice) with all the generated source files.
5. You will have to run the CobaltBenchmark executable; as it runs, it will write multiple SolutionBenchmarkTime.xml files recording how fast each solution is for respective problems.

Note - If you're benchmarking many problems (which we do have to do for generating a full BLAS backend), CobaltBenchmark may run out of memory; for this reason, you can run "CobaltBenchmark -h" to see commandline parameters which allow you to only run sub-portions of the benchmark at a time.
