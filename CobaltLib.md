Once you have run the benchmark, and have that performance data, you're ready to build the final target TensileLib which will cause CMake to run TensileGenBackend.py to generate the library as follows:

1. TensileGenBenchmark.py reads in all the "\*.xml" files in the target directory and reads in all the problem-solution-pairs (PSPs) which consist of a problem, solution and the benchmark time.
2. The PSPs are stored into a heirarchal data structure to organize data by device, problem description and problem size.
3. The script SolutionSelectionWriter.py writes a heirarchy of solution selection logic which looks like:
  1. getSolution\_Top(problem) - match which device the problem targets
  2. getSolution\_Device( problem ) - determine which ExactMatch (involves every part of a problem description except for the sizes of the tensor dimensions) the problem targets
  3. getSolution\_Device\_ExactMatch( problem ) - determine which solution is best for the problem size.
4. The scripts also write out the kernels and solutions which are actually used by the library backend, and a cmake script which specifies that the library has to be built with all these generated files.
5. The build system builds TensileLib.lib.
