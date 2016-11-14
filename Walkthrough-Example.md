### Setup a directory
```
mkdir TensileWalkthrough
cd TensileWalkthrough
git clone https://github.com/RadeonOpenCompute/Tensile.git repo
mkdir build
cd build
```

### Run the gemm client to create problems.xml
```
cmake ../repo
cmake --build . --target gemm
./clients/Debug/gemm
```
This will create an xml file in build/ProblemXMLs. In this step, gemm is linking TensileLogger, which just logs the API calls to the problems xml file.

### Run TensileBenchmark
```
python ../repo/TensileGen/Tensile.py --backend hip
```
This will create an xml file in build/SolutionXMLs

### Configure gemm to link the full TensileLib library
```

```