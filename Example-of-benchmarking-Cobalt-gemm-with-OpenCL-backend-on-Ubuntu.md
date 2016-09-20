
Suppose Cobalt source folder is Cobalt_DIR.
I suggest you to read Cobalt_DIR/cmake/FindOpenCL.cmake
to set the environment variables you want. Also make sure 

*    file "/etc/OpenCL/vendors/amdocl64.icd" exists

*    libamdocl64.so in your LD_LIBRARY_PATH

### Steps: 

1. Edit line 196-218 of source file "Cobalt_DIR/client/gemm/gemm.cpp" 

      specify transpose, matrix size, stride, etc. 

      e.g. if I let stride = 96, stride_incr = 96. sizeMax = 5760, 

      Cobalt will benchmark square matrices of size ranging [0, 5760] with increment 96. 

        so in total, there is 5760/96 = 60 matrix problems           

1. Build Cobalt through cmake or cmake-gui. 
   Choose OpenCL as the backend. 
   Say, the Cobalt building folder is Cobalt_BUILD

1. "cd Cobalt_BUILD/clients"
  
   "make" 
   
    verify the "gemm" executable by "./Cobalt_BUILD/clients/gemm/gemm" 
     
    You will see the profiles of the GPU device and descriptions of the 60 matrix problems. 

    Notice, you can build the "gemm" executable separately even you fail to build CobaltBenchmark as discussed later.

1. "cd Cobalt_BUILD" 

   "make CobaltBenchmark" 

1. type another "make CobaltBenchmark"  
 
   You always need to make at least twice due to a python bug.

1.  if there are errors, you may want to 
   
    "cd Cobalt_BUILD/CobaltGenerated/CobaltBenchmark/XML_ApplicationProblemTraces/"

    delete unwanted *.xml

    in the wanted *.xml files, make sure there is no space in variable d0.


1.   "cd Cobalt_BUILD/CobaltBenchmark" 

     run the benchmark executable generated 

      "./CobaltBenchmark > output.txt"

      Then, Cobalt is benchmarking and dump results in output.txt 