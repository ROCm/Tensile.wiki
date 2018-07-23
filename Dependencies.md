# CMake
- CMake 2.8

# Python and YAML
#### (One time only)
* Ubuntu: `sudo apt install python2.7 python-yaml`
* CentOS: `sudo yum install python PyYAML`
* Fedora: `sudo dnf install python PyYAML`

# Compilers
- For Tensile\_BACKEND = OpenCL1.2 _(untested)_
  - Visual Studio 14 (2015). (VS 2012 may also be supported; c++11 should no longer be required by Tensile. Need to verify.)
  - GCC 4.8 and above
- For Tensile\_BACKEND = HIP
  - Public ROCm