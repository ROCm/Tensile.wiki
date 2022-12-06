Selecting the optimal kernel/solution for an arbitrary GEMM (or tensor contraction), is an area of active development. Experimental selection is provided to allow users early access to the latest developments. They may improve performance for some GEMMS, however there are no guarantees.

Currently only available for:
- Aldebaran
- f32_r, f16_r and bf16_r (with high precision accumulate)
- NN, NT and TN transpose types

The table below illustrates mean efficiency speedup (compared to the existing selection method), computed from a large sample of random GEMM sizes.  
| Data Types  | Transpose Types | Aldebaran | Aldebaran 104 CU |
| ----------- | --------------- | --------- | ---------------- |
| FP16        | NN<br>NT<br>TN  | 1.2x<br>1.1x<br>1.4x | 1.2x<br>1.1x<br>1.5x |
| FP32        | NN<br>NT<br>TN  | 1.2x<br>1.1x<br>1.1x | 1.2x<br>1.1x<br>1.2x |
| BF16        | NN<br>NT<br>TN  | 1.2x<br>1.2x<br>1.4x | 1.2x<br>1.3x<br>1.5x |

Experimental selection is enabled/disabled using the `TENSILE_EXPERIMENTAL_SELECTION` environmental variable (see [here](https://github.com/ROCmSoftwarePlatform/Tensile/wiki/Environment-Variables) for details).