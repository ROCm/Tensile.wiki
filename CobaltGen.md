The Cobalt generator is a suite of python scripts for generating gpu kernels, their enqueueing code and other support code.

- **CobaltGenBackend:** top level script for generating the source files for CobaltLib
  1. Uses **FileReader** to read the solution benchmark times from xml files in target directory.
  2. Uses **SolutionSelectionWriter** to determine which solutions are the fastest and to write the solution selection logic.
  3. Uses **SolutionWriter** and **FileWriter** to write the solution files.
  4. Uses **KernelWriter** and **FileWriter** to write the kernel files.

- **CobaltGenBenchmark:**
  1. 
- **FileReader:**
- **FileWriter:** 
- **KernelWriter:**
- **SolutionCandidateGenerator:**
- **SolutionSelectionWriter:**
- **SolutionWriter:**
- **Structs:**