The Tensile generator is a suite of python scripts for generating gpu kernels, their enqueueing code and other support code.

- **TensileGenBackend:** top level script for generating the source files for TensileLib.
  1. Uses **FileReader** to read the solution benchmark times from xml files in target directory.
  2. Uses **SolutionSelectionWriter** to determine which solutions are the fastest and to write the solution selection logic.
  3. Uses **SolutionWriter** and **FileWriter** to write the solution files.
  4. Uses **KernelWriter** and **FileWriter** to write the kernel files.

- **TensileGenBenchmark:** top level script for generating the source files for TensileBenchmark.
  1. Uses **FileReader** to read the application problems from xml files in target directory.
  2. Uses **SolutionCandidateGenerator** to enumerate which solutions should be benchmarked for each problem.
  3. Uses **SolutionWriter** and **FileWriter** to write the solution files.
  4. Uses **KernelWriter** and **FileWriter** to write the kernel files.

- **FileReader:** Reads problems, solutions and benchmark and validation data from xml files.
- **FileWriter:** Writing all generated files.
- **KernelWriter:** Writes kernels to strings for **FileWriter** to write.
- **SolutionCandidateGenerator:** Enumerates all the solutions which should be benchmarked for each problem.
- **SolutionSelectionWriter:** Writes the solution selection logic for TensileLib's getSolutionForProblem() API.
- **SolutionWriter:** Writes the solution classes to strings for **FileWriter** to write.
- **Structs:** Declares the data structures (Tensor, Device, Problem...) similarly to Tensile.h.