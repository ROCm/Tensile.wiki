#Tests#
Tensile offers multiple test suites- Host Library Tests, and Unit Tests. There's also support for linting and format checking.

##Required Dependencies##
To build and run the tests, you need to install googletest (libgtest-dev), tox, python3-setuptools, python3-yaml, python3-pytest, llvm (>=6.0, e.g. llvm-6.0-dev), boost (>=1.53, e.g. libboost-program-options-dev), OpenMP (libomp-dev), python3-pip, wheel, and pyyaml

##Linting and Format Checking##
Format checking is done via a pre-commit Perl script available in .githooks/pre-commit. 
Linting can be done by running lint inside of tox, or running pylint.  
> tox --workdir /tmp/.tensile-tox -e lint

##Host Library Tests##
Host Library Tests can be built and ran using the following commands:
> git submodule init
> mkdir build && cd build
>cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo -DCMAKE_CXX_COMPILER=/opt/rocm/bin/hipcc -DCODE_OBJECT_VERSION=V3 -DTensile_ROOT=$(pwd)/../Tensile ../HostLibraryTests
>make -j
>./TensileTests

##Unit Tests##
Unit Tests are ran using the virtual testing environment tool called tox. There are 2 main filters: pre-checkin, and extended. Be sure to run pre-checkin tests locally before opening a PR.
> tox --workdir test_dir -e py35 -- Tensile/Tests -m pre_checkin --tensile-options=-cxx-compiler=hipcc