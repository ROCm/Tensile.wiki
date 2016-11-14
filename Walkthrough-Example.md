### Setup a directory
```sh
mkdir TensileWalkthrough
cd TensileWalkthrough
git clone https://github.com/RadeonOpenCompute/Tensile.git repo
mkdir build
cd build
```

### Run the gemm client to create problems.xml
```sh
cmake ../repo
cmake --build . --target gemm
./clients/Debug/gemm
```
This will create an xml file in build/ProblemXMLs. In this step, gemm is linking TensileLogger, which just logs the API calls to the problems xml file.

### Run TensileBenchmark
```Python
python ../repo/TensileGen/Tensile.py --backend hip
```
This will create an xml file in build/SolutionXMLs

### Configure gemm's CMake to link the full TensileLib library
Edit TensileWalkthrough/repo/clients/gemm/CMakeLists.txt and change
```CMake
add_tensile_lib(TensileLib_GEMM EXCLUDE_FROM_ALL
  PROBLEMS ${Tensile_DIR_PROBLEMS}
  BACKEND ${Tensile_BACKEND}
  ENABLE_LOGGER
}
```
to
```CMake
add_tensile_lib(TensileLib_GEMM EXCLUDE_FROM_ALL
  PROBLEMS ${Tensile_DIR_PROBLEMS}
  SOLUTIONS ${Tensile_DIR_PROBLEMS}/../SolutionXMLs/
  BACKEND ${Tensile_BACKEND}
  ENABLE_LOGGER
}
```

### Rebuild gemm with full backend
```sh
cmake --build . --target gemm
```
Now, when the gemm client build, you should see many kernel and solution .cpp files (named CT_SSSSS_Cij_Sk_Aik_Bjk...) getting compiled too.