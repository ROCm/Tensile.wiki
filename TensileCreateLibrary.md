## Definitions
**Benchmark Run:** Given a benchmark config (see Tensile/Configs/ for examples), generate a set of potential suitor solutions to solve a problem defined by parameterized properties. Run the generated kernels with specified sizes / ranges and record their performance. The best performing kernels for the given benchmark are selected and written to out as Library Logic.

**Library Logic:** One or more .yaml files containing benchmarking output results (usually one per gfx architecture, per benchmark problem). They consist of kernel meta-data and mappings to problems that it can solve, and performance data at particular sizes.

**Solution** Solutions are basically a parameterized representations of a kernels intended to solve a specific problem. In the case we are solving a GEMM type of problem, a solution will encapsulate a set of fixed parameters that are applied to a generalized GEMM algorithm. 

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

The final kernel libraries and master solution library can then be loaded any client using the Tensile API. Tensile API will map user defined problems to specific kernels that are optimally suited to get the job done.

Where does TensileCreateLibrary come in? TensileCreateLibrary contains components that are suitable for processing solution metadata to generate kernel sources, assemble/compile them, and link them into code object libraries. It is also suitable for combining and managing solution meta-data and their mappings to problems.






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

