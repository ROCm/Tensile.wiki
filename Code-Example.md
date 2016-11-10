Below is an example of how to call the Tensile API from your application. If you link with TensileLogger, this sample would write an xml file with the specified problem. If you link with TensileLib (after you've built TensileLib), it would actually enqueue kernels and write output data into the buffer tensorOnDeviceC.

```c++
/*
 * compiler has defined:
 * Tensile_BACKEND_OPENCL12=1
 * Tensile_BACKEND_HIP=0
 */

#include "Tensile.h"

  TensileStatus status;

  /* Setup
   * Must be called before any other calls to Tensile.
   * The input parameter is an xml file name to where Tensile's logger
   * will record problem, solution and benchmark data.
   */
  std::string logFilePath = "/path/to/log/file.xml";
  status = tensileSetup( logFilePath.c_str() );
  tensileStatusCheck( status );

  /* TensorC
   * A tensor consists of a precision and a list of dimension
   * with each dimension having a stride and a size.
   * The dimensions should be ordered from smallest to largest stride;
   * this is important for Tensile's nomenclature.
   */
  TensileTensor tensorC = tensileCreateEmptyTensor();
  tensorC.dataType = tensileDataTypeSingle;
  tensorC.numDimensions = 2;
  tensorC.dimensions[0].stride = 1;
  tensorC.dimensions[0].size = 64;
  tensorC.dimensions[1].stride = 64;
  tensorC.dimensions[1].size = 256;

  /* TensorA */
  TensileTensor tensorA = tensileCreateEmptyTensor();
  tensorA.dataType = tensileDataTypeSingle;
  tensorA.numDimensions = 2;
  tensorA.dimensions[0].stride = 1;
  tensorA.dimensions[0].size = 64;
  tensorA.dimensions[1].stride = 64;
  tensorA.dimensions[1].size = 1024;

  /* TensorB */
  TensileTensor tensorB = tensileCreateEmptyTensor();
  tensorB.dataType = tensileDataTypeSingle;
  tensorB.numDimensions = 2;
  tensorB.dimensions[0].stride = 1;
  tensorB.dimensions[0].size = 256;
  tensorB.dimensions[1].stride = 256;
  tensorB.dimensions[1].size = 1024;

  /* Operation */
  TensileOperationType operationType = tensileOperationTypeContraction;
  TensileDataType alphaType = tensileDataTypeSingle;
  TensileDataType betaType = tensileDataTypeSingle;
  bool useOffsets = true; // always true, for now

  /* Index Assignments
   * Tensile automatically assigns integers to indices/dimensions as follows:
   * Indices of tensor C are numbered 0->N-1 (number of dimensions of C).
   * Indices of summation are numbered beginning with N.
   * So, for the equation
   * C[i,j] = Sum(k) A[i,k] * B[j,k] (sgemm_NT)
   * i = dim 0
   * j = dim 1
   * k = dim 2
   * Next, to describe the problem we want to solve (which dimensions
   * get multiplied together, and to which C dimension do they get written),
   * we specify the index assignments of A and B.
   * A[i,k] is represented as {0, 2} // i->0, k->2
   * B[j,k] is represented as {1, 2} // j->1, k->2
   */
  std::vector<unsigned int> indexAssignmentsA(2);
  indexAssignmentsA[0] = 0;
  indexAssignmentsA[1] = 2;
  std::vector<unsigned int> indexAssignmentsB(2);
  indexAssignmentsB[0] = 1;
  indexAssignmentsB[1] = 2;

  /* Device Profile
   * Because the optimal kernel may depend on which device is being targeted,
   * the target device is part of the "problem".
   * The TensileDeviceProfile is the list of TensileDevices that you want
   * to run on; current only one device per profile is supported (no multi-gpu).
   * You can create your own TensileDeviceProfile object or have
   * Tensile's api enumerate them for you (shown below).
   */
  unsigned int numProfiles;
  status = tensileEnumerateDeviceProfiles(nullptr, &numProfiles);
  tensileStatusCheck( status );
  TensileDeviceProfile *deviceProfiles = new TensileDeviceProfile[numProfiles];
  tensileEnumerateDeviceProfiles(deviceProfiles, &numProfiles);
  TensileDeviceProfile *deviceProfile = deviceProfiles[0];

  /* Problem
   * The "problem" is the culmination of all prior objects;
   * it describes exactly what the user wants to be solved.
   *
   * Performance: this function constructs a c++ object whose constructor
   * creates some internal state, so it takes medium time.
   * It recommended to avoid creating a new problem for every enqueue;
   * try architecting your code to enqueue multiple times for each
   * problem creation / solution lookup.
   */
  TensileProblem problem;
  status = tensileCreateProblem(
      &problem,
      tensorC,
      tensorA,
      tensorB,
      &indexAssignmentsA[0], // plain pointer
      &indexAssignmentsB[0], // plain pointer
      operationType,
      alphaType,
      betaType,
      useOffsets,
      deviceProfile);
  tensileStatusCheck( status );

  /* Validate Problem
   * Since there's so much opportunity for mistakes in setting up the problem,
   * such as if index assigningments were {0, 2} and {0, 1},
   * there is a specific API for verifying that the created problem
   * is a valid one.
   *
   * Performance: this operation takes a bit of time (and more checks
   * may be added later), so it recommended only for initial debugging help,
   * then removed for high-performance.
   */
  status = tensileValidateProblem( problem );
  tensileStatusCheck( status );


  /* Solution
   * After creating the problem description, we need Tensile's backend
   * to lookup and return which solution is the fastest for that problem.
   *
   * Performance: this function evaluates many conditionals,
   * including a string comparison (device name) just to lookup
   * the Solution object. After finding the object, it calls a constructor
   * which prepares every argument for every kernel, including
   * number and size of work-groups.
   * This function takes a relatively long time.
   * It recommended to avoid looking up a solution for every enqueue;
   * try architecting your code to enqueue multiple times for each
   * problem creation / solution lookup.
   */
  TensileSolution solution;
  status = tensileGetSolutionForProblem( &solution, problem );
  tensileStatusCheck( status );

  /* Destroy Problem
   * Problem can be destroyed as soon as getSolution returns since
   * solution object holds its own copy of the problem.
   */
  status = tensileDestroyProblem( problem );
  tensileStatusCheck( status );

  /* User Data
   * These are the data and OpenCL objects the user creates.
   */
  float alpha = 1.f;
  float beta = 0.f;
  cl_mem tensorOnDeviceC = nullptr; // user allocates
  cl_mem tensorOnDeviceA = nullptr; // user allocates
  cl_mem tensorOnDeviceB = nullptr; // user allocates
  cl_command_queue queue0 = nullptr; // user allocates
  cl_command_queue queue1 = nullptr; // user allocates
  cl_command_queue queue2 = nullptr; // user allocates
  cl_command_queue queue3 = nullptr; // user allocates

  /* User Data -> Tensile Data
   * User's data must be stored in Tensile's containers for the API
   * (this is so we can support multiple backends with one API).
   */
  TensileTensorData      tensorDataC{ tensorOnDeviceC, 0 };
  TensileTensorDataConst tensorDataA{ tensorOnDeviceA, 0 };
  TensileTensorDataConst tensorDataB{ tensorOnDeviceB, 0 };
  TensileScalarData alpha{ &alpha };
  TensileScalarData beta{ &beta };
  TensileControl control = tensileCreateEmptyControl();
  control.numQueues = 4;
  control.queues[0] = queue0;
  control.queues[1] = queue1;
  control.queues[2] = queue2;
  control.queues[3] = queue3;

  /* Enqueue
   * Enqueues all the kernels belonging to the solution.
   * It is asynchronous / non-blocking, so the user is responsible for
   * waiting for the solution to complete (described below).
   *
   * Performance: very fast! This is the API you want to call the most.
   * For the OpenCL backend, it calls clSetKernelArg() for each
   * kernel argument then clEnqueueNDRangeKernel(); that's it.
   * For the HIP backend, it just calls the enqueue command.
   */
  status = tensileEnqueueSolution(
    solution,
    tensorDataC,
    tensorDataA,
    tensorDataB,
    alpha,
    beta,
    &control );
  tensileStatusCheck( status );

  /* Wait
   * The user is responsible for flushing / finishing the queues or waiting
   * on specific event objects, if desired.
   */
  for (unsigned int i = 0; i < control.numQueuesUsed; i++) {
    clFinish( control.queues[i] );
  }

  /* Destroy Solution
   * Deletes memory associated with the solution object, but it keeps
   * the kernels in the global kernel map in case others solutions
   * use them.
   */
  status = tensileDestroySolution( solution );
  tensileStatusCheck( status );

  /* Teardown
   * After tearing down, Tensile cleans up all its own memory
   * (calls clReleaseKernel on the cached kernels), except maybe
   * for a few small global static objects on the stack and get deleted
   * upon exit of the application.
   */
  status = tensileTeardown();
  tensileStatusCheck( status );

```

# Runtime Behavior

For OpenCL only, the kernels are compiled during the first call to tensileEnqueueSolution(); however, you can call enqueue with the tensorData pointers set to nullptr, and Tensile will compile the kernels then return, giving users the option to pre-compile kernels when they want.

After a kernel has been compiled, it is stored in a thread-local map, so it never has to be compiled again. Its gets mapped using the key {cl\_context, cl\_device, \*kernelString}, so using the same solution for a different device or context will trigger having to re-compile the kernel.

Tensile is designed to be thread safe. Any bugs you may find to the contrary, please help us fix them.