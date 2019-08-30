# CMake
- CMake 3.5

# Python and YAML
#### (One time only)
* Ubuntu: `sudo apt install python3 python-yaml`
* CentOS: `sudo yum install python3 PyYAML`
* Fedora: `sudo dnf install python3 PyYAML`

# Compilers
- For Tensile\_BACKEND = OpenCL1.2 _(untested)_
  - Visual Studio 14 (2015). (VS 2012 may also be supported; c++11 should no longer be required by Tensile. Need to verify.)
  - GCC 4.8 and above
- For Tensile\_BACKEND = HIP
  - Public ROCm