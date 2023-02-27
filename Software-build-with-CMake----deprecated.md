## General information
**AREG SDK** source codes can be compiled using `cmake`.<br/>
**Supported compilers**: GNU compilers _g++_ / _gcc_, _cygwin g++_ / _cygwin gcc_, _clang++_ / _clang_, _Microsoft Visual C++_ (_MSVC_).<br/>
**Supported platforms**: 32- or 64-bit _Linux_, _Cygwin_ or _Windows_.<br/>
**Dependencies**: _AREG SDK_ uses [`googletest`](https://github.com/google/googletest) sources as a submodule. Optionally it may require additional libraries if compile AREG extensions (_AREG extended_).

> 💡 The other compilers and other platforms are not tested yet. See [the list](https://github.com/aregtech/areg-sdk/blob/master/.github/workflows/cmake.yml#L24) for possible combinations of compilation with `cmake`.

---

## How to clone source code

## Build with default settings

To clone all sources, open terminal, switch to the projects folder to clone, configure and build applications:
```bash
# Step 1: Get sources from GitHub including submodules
$ git clone --recurse-submodules https://github.com/aregtech/areg-sdk.git
$ cd areg-sdk

# Step 2: Initialize cache and build configuration in folder './build' folder.
$ cmake -B ./build

# Step 3: Compile sources by calling: cmake --build ./build [-j [concurrent jobs]]
$ cmake --build ./build -j8
```
By default, the projects are build with the following settings:
* **Compiler**: `g++`;
* **Build type**: `Release`. 
* **Library type**: `shared`.
* **Build examples**: included.
* **Build unit tests**: included.
* **AREG extended lib**: _not included_.
* **Platform**: Linux or _Cygwin_ for Windows.

> 💡 For more details of cloning _AREG engine_ sources and submodules see [_Clone source codes_](https://github.com/aregtech/areg-sdk/wiki/01.-Clone-source-codes#clone-sources) page.

## Custom compilation

To build application with other options follow the next steps described bellow.

### Step 1: Clone codes.

_AREG SDK_ uses [googletest](https://github.com/google/googletest) sources as a `submodule`. To clone all sources, open terminal, switch to the projects folder and clone them and switch to root folder
```bash
# Step 1: Get sources from GitHub including submodules
$ git clone --recurse-submodules https://github.com/aregtech/areg-sdk.git
$ cd areg-sdk
```

### Step 2: Configure projects

Configure the projects using following options passed in command line (the default values are specified with **bold**):
1. **AREG_COMPILER_FAMILY**: select the compiler family to select compilers. Possible values are: **gnu**, `clang`, `msvc`, `cygwin`. Where:
    * `gnu` value selects `g++` and `gcc` compilers for C/C++ sources and compile projects under _Linux_ platform.
    * `clang` value selects `clang++` and `clang` compilers for C/C++ sources and compile project under _Linux_ platform.
    * `msvc` value selects `cl` compiler for C/C++ sources and compile project under _Windows_ platform using native _Win32 API_.
    * `cygwin` value selects `g++` and `gcc` compilers located in `cygwin-root/bin` folder to compile C/C++ sources under Windows using _POSIX API_.
> 💡 Same effect can be achieved using `AREG_CXX_COMPILER` and `AREG_C_COMPILER` variables, where both of them must be specified.
2. **AREG_BUILD_TYPE**: select build type. Possible values are: **Release** or `Debug`.
3. **AREG_BINARY**: select `areg` library type. Possible values are: **shared** or `static`.
4. **AREG_BUILD_TESTS**: include or exclude unit tests in the build. Possible values are: **ON** or `OFF`.
5. **AREG_BUILD_EXAMPLES**: include or exclude examples in the build. Possible values are: **ON** or `OFF`.
6. **AREG_BUILD_ALL**: include or exclude _examples_ and _unit test_ sources. Possible values are: **ON** or `OFF`.
7. **AREG_OUTPUT_DIR**: specify the folder to output files. _By default_ it is **empty**.

---

**Configuration #1**: configure to build shared `areg` library using GCC compilers under Linux platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=gnu -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_ALL=ON
```

Or same:
```bash
$ cmake -B ./build -DAREG_CXX_COMPILER=g++ -DAREG_C_COMPILER=gcc -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default settings, this is same as:
```bash
$ cmake -B ./build
```

---

**Configuration #2**: configure to build static `areg` library using GCC compilers under Linux platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=gnu -DAREG_BINARY=static -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default settings, this is same as:
```bash
$ cmake -B ./build -DAREG_BINARY=static
```

---

**Configuration #3**: configure to build shared `areg` library using Clang compilers under Linux platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=clang -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_ALL=ON
```

Or same:
```bash
$ cmake -B ./build -DAREG_CXX_COMPILER=clang++ -DAREG_C_COMPILER=clang -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default values, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=clang
```

---

**Configuration #4**: configure to build static `areg` library using Clang compilers under Linux platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=clang -DAREG_BINARY=static -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default values, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=clang -DAREG_BINARY=static
```

---

**Configuration #5**: configure to build shared `areg` library using CYGWIN GCC compilers under Windows platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=cygwin -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_ALL=ON
```

Or same (in Windows platform with installed `cygwin`):
```bash
$ cmake -B ./build -DAREG_CXX_COMPILER=g++ -DAREG_C_COMPILER=gcc -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default values, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=cygwin
```

> 💡 The Windows must have installed [cygwin](https://www.cygwin.com/install.html), the `<cygwin-root>/bin` should be included in the `PATH` environment variable, and the following CYGWIN packages should be installed: `automake`, `cmake`, `dos2unix`, `extra-cmake-module`, `flexdll`, `gcc-g++`, `libncurses-devel`, `make`, `ncurses`, `ninja`.

---

**Configuration #6**: configure to build static `areg` library using CYGWIN GCC compilers under Windows platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=cygwin -DAREG_BINARY=static -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default values, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=cygwin -DAREG_BINARY=static
```

> 💡 The Windows must have installed [cygwin](https://www.cygwin.com/install.html), the `<cygwin-root>/bin` should be included in the `PATH` environment variable, and the following CYGWIN packages should be installed: `automake`, `cmake`, `dos2unix`, `extra-cmake-module`, `flexdll`, `gcc-g++`, `libncurses-devel`, `make`, `ncurses`, `ninja`.

---

**Configuration #7**: configure to build shared `areg` library using Microsoft Visual C++ (MSVC) compilers under Windows platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=msvc -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_ALL=ON
```

Or same:
```bash
$ cmake -B ./build -DAREG_CXX_COMPILER=cl -DAREG_C_COMPILER=cl -DAREG_BINARY=shared -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default settings, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=msvc
```

---

**Configuration #8**: configure to build static `areg` library using Microsoft Visual C++ (MSVC) compilers under Windows platform. Build examples and tests:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=msvc -DAREG_BINARY=static -DAREG_BUILD_TYPE=Release -DAREG_BUILD_EXAMPLES=ON -DAREG_BUILD_TESTS=ON
```

Considering default settings, this is same as:
```bash
$ cmake -B ./build -DAREG_COMPILER_FAMILY=msvc -DAREG_BINARY=static
```

---

### Step 3: Build projects

If configuration succeeded, you can build projects:

```bash
$ cmake --build ./build
```

The build binaries are located in the `<areg-sdk-root>/product/build` folder and path depends on selected the configuration.


### Step 4: Run unit tests

If you compiled tests, you can run unit tests from command line:
```bash
$ ctest --test-dir ./build
```

> 💡 Contact us in [Discussions](https://github.com/aregtech/areg-sdk/discussions) if you have questions or suggestions.