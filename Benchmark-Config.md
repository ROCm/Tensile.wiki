Tensile uses an incremental and "programmable" [[benchmarking protocol|Benchmark-Protocol]].

## Example Benchmark config.yaml

```yaml
Parameters:
  PrintLevel: 1
  ForceRedoBenchmarkProblems: False
  ForceRedoLibraryLogic: True
  ForceRedoLibraryClient: True
  CMakeBuildType: Release
  EnqueuesPerSync: 1
  SyncsPerBenchmark: 1
  LibraryPrintDebug: False
  NumElementsToValidate: 128
  ValidationMaxToPrint: 16
  ValidationPrintValids: False
  ShortNames: False
  MergeFiles: True
  PlatformIdx: 0
  DeviceIdx: 0
  DataInitType: 0

BenchmarkProblems:
  # sgemm NN
  - ProblemType:
      OperationType: GEMM
      DataType: s
      TransposeA: False
      TransposeB: True
      UseBeta: True
      Batched: False

    # keep benchmark as single list to make easier to modify in future
    BenchmarkCommonParameters:
      - ProblemSizes: [ [512], [512], [512] ]
      - SplitU: [ 1 ]
      - EdgeType: ["Branch"]
        EdgeMultiKernel: [False]
      - WorkGroupSchedule: [ 1 ]
      - LoopDoWhile: [False]
      - LoopTail: [True]
      - WorkGroupShape: [ 0 ]
      - ThreadTileShape: [ 0 ]
    ForkParameters:
      - WorkGroupEdge: [8, 16]
      - ThreadTileEdge: [2, 4, 8 ]
    BenchmarkForkParameters:
      - NumLoadsCoalescedA: [ 1, 2, 3, 4, 6 ]
      - NumLoadsCoalescedB: [ 1, 2, 3, 4, 6 ]
      - LoopUnroll: [8, 16]
    JoinParameters:
      - MacroTile
      - DepthU
    BenchmarkJoinParameters:
    BenchmarkFinalParameters:
      - ProblemSizes: [ [16, 128], [16, 128], [256] ]

LibraryLogic:
  Dilation: 3
  Threshold: 0.1

LibraryClient:
```

## Structure of config.yaml

Top level data structure whose keys are **Parameters**, **BenchmarkProblems**, **LibraryLogic** and **LibraryClient**.

 - **Parameters** contains a dictionary storing global parameters used for all parts of the benchmarking.
 - **BenchmarkProblems** contains a list of dictionaries representing the benchmarks to conduct; each element, i.e. dictionary, in the list is for benchmarking a single **ProblemType**. The keys for these dictionaries are **ProblemType**, **InitialSolutionParameters**, **BenchmarkCommonParameters**, **ForkParameters**, **BenchmarkForkParameters**, **JoinParameters**, **BenchmarkJoinParameters** and **BenchmarkFinalParameters**. See [[Benchmark Protocol|Benchmark-Protocol]] for more information on these steps.
 - **LibraryLogic** contains a dictionary storing parameters for analyzing the benchmark data and designing how the backend library will select which Solution for certain ProblemSizes.
   - **Dilation:** Smooth the data; convert problem sizes mapping to S[1], S[1], S[4], S[1], S[1] to S[1], S[1], S[1], S[1]. Makes solution selection logic is simpler.
   - **Threshold:** If S[1] has been faster than S[4] for previous problem sizes, than S[4] must be faster than S[1] by threshold before logic switches to it. Makes solution selection logic is simpler.
 - **LibraryClient** contains a dictionary storing parameters for actually creating the library and creating a client which calls into the library.
   - N/A


## Global Parameters
 - **Name:** Prefix to add to API function names; typically name of device.
 - **PrintLevel:**  0=Tensile prints nothing, 1=prints some, 2=prints a lot.
 - **ForceRedoBenchmarkProblems:**  False means don't redo a benchmark phase if results for it already exist.
 - **ForceRedoLibraryLogic:**  False means don't re-generate library logic if it already exist.
 - **ForceRedoLibraryClient:**  False means don't re-generate library client if it already exist.
 - **CMakeBuildType:**  Release or Debug
 - **EnqueuesPerSync:**  Num enqueues before syncing the queue.
 - **SyncsPerBenchmark:**  Num queue syncs for each problem size.
 - **LibraryPrintDebug:**  True means Tensile solutions will print kernel enqueue info to stdout
 - **NumElementsToValidate:**  Number of elements to validate; 0 means no validation.
 - **ValidationMaxToPrint:**  How many invalid results to print.
 - **ValidationPrintValids:**  True means print validation comparisons that are valid, not just invalids.
 - **ShortNames:**  Convert long kernel, solution and files names to short serial ids.
 - **MergeFiles:**  False means write each solution and kernel to its own file.
 - **PlatformIdx:**  OpenCL platform id.
 - **DeviceIdx:**  OpenCL or HIP device id.
 - **DataInitType:**  Initialize validation data with 0=random, 1=1's, 2=serial.

The exhaustive list of global parameters and their defaults is stored in Common.py.

## Problem Type Parameters
 - **OperationType:** GEMM or TensorContraction.
 - **DataType:** s, d, c, z, h
 - **UseBeta:** False means library/solutions/kernel won't accept a beta parameter; thus beta=0.
 - **UseInitialStrides:** False means data is contiguous in memory.
 - **HighPrecisionAccumulate:** For tmpC += a*b, use twice the precision for tmpC as for DataType.
 - **ComplexConjugateA:** True or False; ignored for real precision.
 - **ComplexConjugateB:** True or False; ignored for real precision.

For OperationType=GEMM only:

 - **TransposeA:** True or False.
 - **TransposeB:** True or False.
 - **Batched:** True or False.

For OperationType=TensorContraction only (showing batched gemm NT: C[ijk] = Sum[l] A[ilk] * B[jlk])

 - **IndexAssignmentsA:** [0, 3, 2]
 - **IndexAssignmentsB:** [1, 3, 2]
 - **NumDimensionsC:** 3.

## Benchmark / Solution Parameters
 - **LoopDoWhile:** True=DoWhile loop, False=While or For loop
 - **LoopTail:** Additional loop with LoopUnroll=1.
 - **EdgeType:** Branch, Shift or None
 - **EdgeMultiKernel:** Enqueue multiple kernels; True not supported.
 - **PadLDS:** Padding to add to LDS rows to avoid bank conflicts; usually 0 or 1.
 - **WorkGroupEdge:** Size of one edge of work-group, i.e., 8 means 8x8 work-group.
 - **WorkGroupShape:** -1=2*WGExWGE, 0=WGExWGE, 1=WGExWGE*2
 - **ThreadTileEdge:** Size of one edge of thread tile, i.e., 4 means 4x4 thread-tile.
 - **ThreadTileShape:** Same as WorkGroupShape
 - **SplitU:** Split up summation to create more concurrency; currently unsupported.
 - **Prefetch:** True means loop should prefetch data one iteration ahead.
 - **WorkGroupMapping:** In what order will work-groups compute C; affects cacheing.
 - **LoopUnroll:** How many iterations to unroll inner loop; helps loading coalesced memory.
 - **MacroTile:** Derrived from WorkGroup*ThreadTile.
 - **DepthU:** Derrived from LoopUnroll*SplitU.
 - **NumLoadsCoalescedA:** Number of loads from A in coalesced dimension.
 - **NumLoadsCoalescedB:** Number of loads from B in coalesced dimension.

The exhaustive list of solution parameters and their defaults is stored in Common.py.

## Defaults
Because of the flexibility / complexity of the benchmarking process and, therefore, of the config.yaml files; Tensile has a default value for every parameter. If you neglect to put LoopUnroll anywhere in your benchmark, rather than crashing or complaining, Tensile will put the default LoopUnroll options into the default phase (common, fork, join...). This guarantees ease of use and more importantly backward compatibility; every time we add a new possible solution parameter, you don't necessarily need to update your configs; we'll have a default figured out for you.

However, this may cause some confusion. If your config fork 2 parameters, but you see that 3 were forked during benchmarking, that's because you didn't specify the 3rd parameter anywhere, so Tensile stuck it in its default phase, which was forking (for example). Also, specifying `ForkParameters:` and leaving it empty isn't the same as leaving JoinParameter out of your config. If you leave ForkParameters out of your config, Tensile will add a ForkParameters step and put the default parameters into it (unless you put all the parameters elsewhere), but if you specify ForkParameters and leave it empty, then you won't work anything.

Therefore, it is safest to specify all parameters in your config.yaml files; that way you'll guarantee the behavior you want. See /Tensile/Common.py for the current list of parameters.
