# Solution / Kernel Parameters
 - **LoopDoWhile:** True=DoWhile loop, False=While or For loop
 - **LoopTail:** Additional loop with LoopUnroll=1.
 - **EdgeType:** Branch, ShiftPtr or None
 - **WorkGroup:** [dim0, dim1, LocalSplitU]
 - **ThreadTile:** [dim0, dim1]
 - **GlobalSplitU:** Split up summation among work-groups to create more concurrency. This option launches a kernel to handle the beta scaling, then a second kernel where the writes to global memory are atomic.
 - **PrefetchGlobalRead:** True means outer loop should prefetch global data one iteration ahead.
 - **PrefetchLocalRead:** True means inner loop should prefetch lds data one iteration ahead.
 - **WorkGroupMapping:** In what order will work-groups compute C; affects cacheing.
 - **LoopUnroll:** How many iterations to unroll inner loop; helps loading coalesced memory.
 - **MacroTile:** Derrived from WorkGroup*ThreadTile.
 - **DepthU:** Derrived from LoopUnroll*SplitU.
 - **NumLoadsCoalescedA,B:** Number of loads from A in coalesced dimension.
 - **GlobalReadCoalesceGroupA,B:** True means adjacent threads map to adjacent global read elements (but, if transposing data then write to lds is scattered).
 - **GlobalReadCoalesceVectorA,B:** True means vector components map to adjacent global read elements (but, if transposing data then write to lds is scattered).
 - **VectorWidth:** Thread tile elements are contiguous for faster memory accesses. For example VW=4 means a thread will read a float4 from memory rather than 4 non-contiguous floats.
 - **KernelLanguage:** Whether kernels should be written in source code (HIP, OpenCL) or assembly (gfx803, gfx900, ...).

The exhaustive list of solution parameters and their defaults is stored in Common.py.

# Kernel Parameters Affect Performance

The kernel parameters affect many aspects of performance. Changing a parameter may help address one performance bottleneck but worsen another. That is why searching through the parameter space is vital to discovering the fastest kernel for a given problem.

[[/images/tensile_kernel_parameters_performance_interdependencies.png | Kernel parameters affect performance.]]

# How N-Dimensional Tensor Contractions Are Mapped to Finite-Dimensional GPU Kernels

For a traditional GEMM, the 2-dimensional output, C[i,j], is mapped to launching a 2-dimensional grid of work groups, each of which has a 2-dimensional grid of work items; one dimension belongs to i and one dimension belongs to j. The 1-dimensional summation is represented by a single loop within the kernel body.

# Special Dimensions: D0, D1 and DU
To handle arbitrary dimensionality, Tensile begins by determining 3 special dimensions: D0, D1 and DU.

D0 and D1 are the free indices of A and B (one belongs to A and one to B) which have the shortest strides. This allows the inner-most loops to read from A and B the fastest via coalescing. In a traditional GEMM, every matrix has a dimension with a shortest stride of 1, but Tensile doesn't make that assumption. Of these two dimensions, D0 is the dimension which has the shortest tensor C stride which allows for fast writing.

DU represents the summation index with the shortest combined stride (stride in A + stride in B); it becomes the inner most loop which gets "U"nrolled. This assignment is also mean't to assure fast reading in the inner-most summation loop. There can be multiple summation indices (i.e. embedded loops) and DU will be iterated over in the inner most loop.

# GPU Kernel Dimension
OpenCL allows for 3-dimensional grid of work-groups, and each work-group can be a 3-dimensional grid of work-items. Tensile assigns D0 to be dimension-0 of the work-group and work-item grid; it assigns D1 to be dimension-1 of the work-group and work-item grids. All other free or batch dimensions are flattened down into the final dimension-2 of the work-group and work-item grids. Withing the GPU kernel, dimensions-2 is reconstituted back into whatever dimensions it represents.