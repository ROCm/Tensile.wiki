Tensile uses an incremental and "programmable" [[benchmarking protocol|Benchmarking-Protocol]].

Below is an example yaml file which Tensile uses to conduct a benchmark.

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
