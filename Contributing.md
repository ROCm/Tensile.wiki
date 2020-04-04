We'd love your help, but...

1. Never check in a tab (\t); use 4 spaces.
2. Follow the coding style of the file you're editing (also see the linting procedure below).
3. Make pull requests against *develop* branch.
4. Rebase your develop branch against ROCmSoftwarePlatform::Tensile::develop branch right before pull-requesting.
5. In your pull request, state what you tested (which OS, what drivers, what devices, which config.yaml's) so we can ensure that your changes haven't broken anything.
6. To verify your change passes the automated tests, follow the testing procedure below.

***

# Testing

## Lint

Python scripts can be run through a linting program using tox (needs tox 3.14.5 and python 3.5 or newer):

```bash
tox -v --workdir /tmp/.tensile-tox -e lint
```

Or by running pyflakes (version 2.1.1 or newer) directly from the repo's root directory:

```bash
pyflakes ./Tensile
```

## Client Tests

HostLibraryTests are built on gtest. To run these tests you must download the submodule:

```bash
git submodule update --init
```

The following steps show how to build and run all host library tests:

```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=<Debug|RelWithDebInfo> -DCMAKE_CXX_COMPILER=<hcc|hipcc> -DCODE_OBJECT_VERSION=<V3|V2> -DTensile_ROOT=<Path to repo>/Tensile ../HostLibraryTests
make -j
./TensileTests
```

For more info on running unit tests, like filtering or repeating test cases, see the following documentation: [gtest docs](https://github.com/google/googletest/blob/master/googletest/docs/advanced.md)

## Kernel Tests

Kernel tests are built in pytest, and require the filelock package. A tox.ini file is provided to help setup and run tests (needs tox 3.14.5 and python 3.5 or newer):

```bash
tox -v --workdir <Path to temp directory> -e py35 -- ./Tensile/Tests -m <Test marks to run>
```

Alternatively, you can install pytest and filelock and run the tests directly:

```bash
py.test Tensile/Tests/ -m <Test marks to run> -n <Number of test processes> -v
```

Marks let you filter the tests you want to run. Omitting the parameter will run all available tests. Typically you can use the marks _unit_, _pre_checkin_, or _extended_ to run the corresponding category of tests. Other marks are available to further narrow down a set of tests; for a full list, see pytest.ini in the main Tensile directory.

### Build Directory

Specifying a build directory can speed up the tests by reusing the client executable between invocations of pytest.  An absolute path should be specified:

```bash
py.test Tensile/Tests/ -m <Test marks to run> -n <Number of test processes> -v --builddir `pwd`/build
```

### Tensile options override

You can also override any options that can be specified at the command line with `--tensile-options`

```bash
py.test Tensile/Tests/ ... --tensile-options=--debug
```