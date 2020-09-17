## Definitions
**Benchmark Run:** Given a benchmark config (see Tensile/Configs/ for examples), generate a set of potential suitor solutions to solve a problem defined by parameterized properties. Run the generated kernels with specified sizes / ranges and record their performance. The best performing kernels for the given benchmark are selected and written to out as Library Logic.

**Library Logic:** One or more .yaml files containing benchmarking output results (usually one per gfx architecture, per benchmark problem). They consist of kernel meta-data and mappings to problems that it can solve, and performance data at particular sizes.

**Solution:** Solutions are basically a parameterized representations of a kernels intended to solve a specific problem. In the case we are solving a GEMM type of problem, a solution will encapsulate a set of fixed parameters that are applied to a generalized GEMM algorithm. 

**Predicate:** A predicate is basically a test to either affirm or negate a condition.

## Rationale
Every problem that can be solved with a generalized algorithm can be customized based on the application. In this case, we are solving problems on AMDGPUs which are highly configurable and can get things done in many ways. We have many choices of distributing workload, hardware resources, vector parallelization or unrolling loops just to name a few. How do we know which are the best choices, guaranteeing correct results with the best performance?

One way that we can deal with this is by considering parameterized benchmarks. We choose parameters and problem sizes that we are interested in, and try different combinations of these values to gain insight on their effects of correctness and performance. Once validated for correctness and show relative performance advantages, each of these combinations is considered a valid 'solution' to the problem.

In a GEMM context, each solution will generate a unique kernel whose code implements the GEMM algorithm, specialized by fixed parameters. For example, a solution with parameter ThreadTile: [4, 8] will generate a kernel who will solve the GEMM problem in a slightly different way than a kernel whose solution whose parameter is ThreadTile: [8, 16]. Both can achieve the same numerical results, but one may perform better than the other in certain circumstances.

One of the main goals of Tensile is to gather the fastest kernels possible to solve any variation of given problem, based insights gained from benchmarking. Users of the Tensile API therefore don't need to be domain experts in AMDGPUs to get the best possible performance solutions for the problems they are trying to solve.

## Benchmarking process
Components from TensileCreateLibrary are used in a few different steps of the benchmarking process. Let's review:
1. Benchmark config files (.yaml) are created by hand. Problem type and properties are defined, then interesting solution properties are parameterized to ranges of values that are applicable. Example: see Tensile/Configs
2. Tensile benchmark script is called with a benchmark config as input E.g. `Tensile/bin/Tensile path/to/config.yaml output/dir/`
3. Benchmark config is read, and several 'potential' solutions are generated to test their performance in solving the problem.
4. Kernels are generated from the solutions and linked into a test solution library.
5. A client application is generated to load the test solution library with Tensile API and run performance benchmarks.
6. Performance results are written to file and are analyzed for optimal 'winning' kernels to given problem sizes.
7. Winning kernel meta-data (solutions) are written as Logic Files (.yaml) with performance data.
8. Repeat process for all benchmark configs.
9. Optimal solutions are then read from all Logic File outputs.
10. Kernel libraries are generated from the solutions and their meta-data combined into a master solution library (TensileLibrary.dat)

The final kernel libraries and master solution library can then be loaded by a client using the Tensile API. Tensile API will map user defined problems to specific kernels that are optimally suited to get the job done.

Where does TensileCreateLibrary come in? TensileCreateLibrary contains components that are suitable for processing solution metadata to generate kernel sources, assemble/compile them, and link them into code object libraries. It is also suitable for combining and managing solution meta-data and their problem mappings. 

TensileCreateLibrary is mainly used to aggregate a given set of solutions into a master solution library and to generate and bundle associated kernels into code object libraries. The outputs are specifically the master solution library (TensileLibrary.dat) and the code object libraries (.co/.hsaco).

## Master Solution Library
Now that we have an aggregate of solutions and their kernels, how are solutions solutions selected and kernels executed at run time? To see how this works, we need to know a little bit more about the structure of the Master Solution Library. It is inefficient to check EVERY solution for suitability, so they are organized in a hierarchical structure to drastically reduce search time.

### Predicate Hierarchy
Predicates are used to implement hierarchical searches. At each level of the hierarchy, the predicates must be asserted before moving to the next level.

                                     |HW = 'gfx900'|                                |HW = 'gfx906'|

                                 /                      \                              /   ...  \

                         |Op = 'GEMM TT', T=s|            |Op = 'GEMM TN', T=d|            ...

                           /         \                           / ... \                   ...

         |Prob = StrideA==N |       | Prob = StrideB==N |          ...                     ...

               /             \              / ... \                ...                     ...

     |Sz = MxNxK, Spd=10000 | | Sz = 2Nx5NxK , Spd = 12000|        ...                     ...

             |                            |

           Solution 0                   Solution 1


### Hardware layer
This top level of the hierarchy requires the fewest comparisons as there are a limited amount of supported hardware available. At run time, we can only run kernels built for the hardware installed on the host machine. These are classified by 'gfx' architecture values.

### Operation layer
The operation layer uses a coarse operation classification predicates. This includes things like GEMM TN and input types. There are a few more comparisons at this level.

### Problem layer
The problem predicate layer is more targeted around specific problem properties. For example, a solution may only provide correct results if StrideA=X or StrideB=Y. If deterministic results are required, then we must ensure GSU <= 1. These are more fine grained details, usually about correctness.

### Size and speed
Next, problem sizes are matched based on minimum euclidean distance. Benchmarking is not done for every size imaginable so we must match the closest possible size. At this point we may have a small pool of kernels that can correctly solve the problem and have been previously used to solve a problem of similar size. Based on what we know of the benchmarking, the kernel with the highest speed is selected to ultimately solve the problem.

## Code Object Libraries
Kernels are compiled into shared object libraries. These are identified by their file extensions .co/.hsaco. The only difference between them is that .co libs are ASM kernels and .hsaco libs are SOURCE kernels. Same ABI, same format.

### ASM Kernels
Solutions that have the KernelLanguage: Assembly property use the KernelWriterAssembly object to generate the actual kernel code. This object has the very complicated task of translating all of the solution properties, or meta-data, into a sequence of code modules that are eventually rendered into a string of targeted asm code and saved to file as assembly. The ISA property determines the target graphics architecture of the assembly which is especially important for the object to choose the correct assembly instruction set. For example, the KernelWriterAssembly may dynamically test the assembler for v_mfma instructions for ISA (9,0,6) and will find alternatives if unsupported.

ASM kernels are assembled into .o object files and finally linked into .co files. The file names are obtained from the Solution's Name property.

### Source Kernels
Solutions that have the KernelLanguage: Source property use the KernelWriterSource object to generate the actual kernel code. This object has the very complicated task of translating all of the solution properties, or meta-data, into a sequence of code modules that are eventually rendered into a string of C++ code and saved to file as .h and .cpp sources. The ISA property for source kernels is (0,0,0) which means that source kernels are compiled for all architecture targets. 

Source kernels are compiled and assembled into .o files and extracted into .hsaco code modules per architecture. The file names are obtained from the Solution's Name property and decorated with the architecture target.

### Final Code Object Libraries
Depending on TensileCreateLibrary state for 'MergeFiles', the code object libraries may be linked together into monolithic libraries for each architecture. This just affects the number of library files in the final result of TensileCreateLibrary.

## Tensile API














## Usage:
`$>Tensile/bin/TensileCreateLibrary <Options...> <LogicPath> <OutputPath> <RuntimeLanguage>`

`[-h] Display usage help`

`[--cxx-compiler {hcc,hipcc}]` Compiler override (default hipcc).

`[--code-object-version {V2,V3}]` Code object version override (default V3). 

`[--architecture {all,gfx000,gfx803,gfx900,gfx906,gfx908}]` Architecture override (default all).

`[--merge-files] / [--no-merge-files]` If merge, all kernels are merged to one code object file per architecture (default on).

`[--short-file-names] / [--no-short-file-names]` Windows only option for shortening output files names. Currently disabled.

`[--library-print-debug] / [--no-library-print-debug]` Solutions will print enqueue info when enqueueing a kernel (default off)

`[--no-enumerate]` Disable enumeration of host graphics architecture.

`[--package-library]` 

`[--no-legacy-components]` Don't generate solution source code for old client.

`[--embed-library EMBEDLIBRARY]` Embed (new) library files into static variables. Specify the name of the library.

`[--embed-library-key EMBEDLIBRARYKEY]` Prefix embedded symbols with EMBEDLIBRARYKEY.

`[--new-client-only]` Only build libraries for the new client.

`[--version VERSION]` Embed version into library files.

`[--generate-manifest-and-exit]` In the output directory, create a manifest file of expected outputs only.

`[--library-format {yaml,msgpack}] Choose format of output library (default msgpack). Respective file extensions {.yaml,.dat}

`LogicPath` Path to LibraryLogic .yaml files.

`OutputPath` Output directory.

`{OCL,HIP,HSA}` Chosen runtime language.

