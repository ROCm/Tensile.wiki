
Suppose Tensile source folder is Tensile_DIR.
I suggest you to read Tensile_DIR/cmake/FindOpenCL.cmake
to set the environment variables you want. Also make sure 

*    file "/etc/OpenCL/vendors/amdocl64.icd" exists

*    libamdocl64.so in your LD_LIBRARY_PATH

### Steps: 

1. Edit line 196-218 of source file "Tensile_DIR/client/gemm/gemm.cpp" 

      specify transpose, matrix size, stride, etc. 

      e.g. if I let stride = 96, stride_incr = 96. sizeMax = 5760, 

      Tensile will benchmark square matrices of size ranging [0, 5760] with increment 96. 

        so in total, there is 5760/96 = 60 matrix problems           

1. Build Tensile through cmake or cmake-gui. 
   Choose OpenCL as the backend. 
   Say, the Tensile building folder is Tensile_BUILD

1. "cd Tensile_BUILD"
  
   "make" 
   
    verify the "gemm" executable by "./Tensile_BUILD/clients/gemm/gemm" 
     
    You will see the profiles of the GPU device and descriptions of the 60 matrix problems. 

    Notice, you can build the "gemm" executable separately even you fail to build TensileBenchmark as discussed later.

1. "cd Tensile_BUILD" 

   "make TensileBenchmark" 

1. type another "make TensileBenchmark"  
 
   You always need to make at least twice due to a python bug.

1.  if there are errors, you may want to 
   
    "cd Tensile_BUILD/TensileGenerated/TensileBenchmark/XML_ApplicationProblemTraces/"

    delete unwanted *.xml

    in the wanted *.xml files, make sure there is no space in variable d0.


1.   "cd Tensile_BUILD/TensileBenchmark" 

     run the benchmark executable generated 

      "./TensileBenchmark > output.txt"

      Then, Tensile is benchmarking and dump results in output.txt 