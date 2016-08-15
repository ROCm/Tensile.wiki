The first step to using Cobalt is to enumerate what problems you want Cobalt to solve, and write them to a file. The two ways of doing this are

1. Use one of Cobalt clients or create your own dummy application/client whose sole purpose is to create problems.
2. Incorporate Cobalt into your own application (see code example below), link it with CobaltLogger, then run your application; Cobalt will log all the problems your application requested solutions to.

In either case, you'll need to create a CobaltProblem object. The following code snipet creates a CobaltProblem for sgemm\_NT for M=64, N=256, K=1024, looks up the solution and enqueues it.

# Example Problems

- C\[i,j\] = Sum\[k\] A\[i,k\] * B\[k,j\] (GEMM)
- C\[i,j,k\] = Sum\[l\] A\[i,l,k\] * B\[l,j,k\] (batched-GEMM)
- C\[i,j\] = Sum\[k,l\] A\[i,k,l\] * B\[j,l,k\] (2D summation)
- C\[i,j,k\] = Sum\[l,m\] A\[i,l,m,k\] * B\[j,l,m,k\] (image convolution-esque)
- C\[i,j,k,l,m\] = Sum\[n\] A\[i,k,m,l,n\] * B\[j,k,l,n,m\] (crazy)
- C\[i,j,k,l,m\] = Sum\[n,o\] A\[i,k,m,o,n\] * B\[j,m,l,n,o\] (really crazy)
- and even crazier

# Nomenclature

The indices describe the dimensionality of the problem being solved. A GEMM operation takes 2 2-dimensional matrices as input (totaling 4 input dimensions) and contracts them along one dimension (which cancels out 2 of the dimensions), resulting in a 2-dimensional result.

Whenever an index shows up in multiple tensors, those tensors must be the same size along that dimension but they may have different strides.

There are 3 categories of indices/dimensions that Cobalt deals with: free, batch and bound.

## Free Indices
Free indices are the indices of tensor C which come in pairs; one of the pair shows up in tensor A while the other shows up in tensor B. In the really crazy example above, i/j/k/l are the 4 free indices of tensor C. Indices i and k come from tensor A and indices j and l come from tensor B.

## Batch Indices
Batch indices are the indices of tensor C which shows up in both tensor A and tensor B. For example, the difference between the GEMM example and the batched-GEMM example above is the additional index. In the batched-GEMM example, the index K is the batch index which is batching together multiple independent GEMMs.

## Bound/Summation Indices
The final type of indices are called bound indices or summation indices. These indices do not show up in tensor C; they show up in the summation symbol (Sum[k]) and in tensors A and B. It is along these indices that we perform the inner products (pairwise multiply then sum).

# Limitations
Problem supported by Cobalt must meet the following conditions:
1. There must be at least one pair of free indices.
