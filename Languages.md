# API is C89
The CobaltLIb API (CobaltLib/include/Cobalt.h) is written in C89 so that it will be usable with most software. All of the structs (Except for CobaltProlem and CobaltSolution which are pimpls) are completely allocated on the stack; they all include fixed length arrays for dimensions, devices, queues and so forth.

# Backend is C++11
The CobaltLib backend (behind the API) is written in C++11 to take full advantage of modern language features. When the createProblem API is called, the input parameters are used to construct a Cobalt::Problem object, whose pointer is stored in the CobaltProlem struct. When the getSolution API is called, the Cobalt::Problem object is passed into the constructor of a Cobal::Solution object, whose pointer is stored in the CobaltSolution struct.

# Generator is Python
The backend generator, CobaltGen, is a suite of python scripts used to generate part of the C++11 backend.

# OpenCL & HIP
The device languages Cobalt supports for the gpu kernels is OpenCL&nbsp;1.2 and HIP.