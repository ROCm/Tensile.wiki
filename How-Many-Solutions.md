So, just how many solutions / kernels can Tensile generate?

# Parameters
Tensile has many different parameters which it can tweak when writing solutions and kernels, they are:
- work-group dim0
- work-group dim1
- micro-tile dim0
- micro-tile dim1 
- branch type (branch in kernel or multiple kernels)
- num loads parallel-to-coalesced for tensorA
- load size parallel-to-coalesced for tensorA
- num loads parallel-to-coalesced for tensorB
- load size parallel-to-coalesced for tensorB
- num loads perpendicular-to-coalesced for tensorA
- load size perpendicular-to-coalesced for tensorA
- num loads perpendicular-to-coalesced for tensorB
- load size perpendicular-to-coalesced for tensorB
- unroll of inner loop
- second inner loop with unroll=1 or not
- preprocessor define offsets
- preprocessor define initial strides
- preprocessor define all sizes and strides
- num kernels dim0
- num kernels dim1

The combinatorics of all these options lead to huge number of kernels that Tensile can generate. Tensile therefore provides three levels of thoroughness in generating candidate kernels to benchmark: exhaustive, thorough, fast (few). Tensile's default mode is Fast, so the fewest number of kernels will be generated (tens to hundreds); the thoroughness can be modified in SolutionCandidateGenerator.py.

# Exhaustive
This mode won't bother generating solutions, it will just count them; it's just for fun. It can generate **tens of millions of kernels per problem type**. GEMM itself has many tens of problem types and beyond GEMM (higher dimensionality) there are many more problem types.

# Thorough
This mode is appropriate when working on a new problem type that you have no idea what will be the fastest and you want to be thorough in which kernels you explore. It will generate a few thousand kernels to test.

# Fast
Once we know which kernels should and should not be fast, we encode that into fast mode. The purpose of fast mode is to generate the fewest numbers of kernels which will definitely include the fastest. This will generate tens to a few hundred kernels for "normal" problem sizes, but more for "unusual" problem sizes.
