AREG SDK uses a few preprocessor defined symbols to set to compile framework and applications.

# Preprocessor defined symbols

The list of preprocessor defined symbols:
| Preprocessor | Description and meaning |
| --- | --- |
| **POSIX** | Compile sources with _POSIX API_, details are in [POSIX.md](./POSIX.md). |
| **WINDOWS** | Compile sources with _Win32 API_, details are in [WIN32.md](./WIN32.md). |
| **DEBUG** | Compile Debug configuration. |
| **NDEBUG** | Compile Release configuration. |
| **EXP_AREG_LIB** | Build AREG framework as a _static_ library (same is **EXPORT_STATIC_SYMBOLS**). |
| **EXP_AREG_DLL** | Build AREG framework as a _shared_ library (same is **EXPORT_SHARED_SYMBOLS**). |
| **IMP_AREG_LIB** | Link with _static_ AREG framework library (same is **IMPORT_STATIC_SYMBOLS**). |
| **IMP_AREG_DLL** | Link with _shared_ AREG framework library (same is **IMPORT_SHARED_SYMBOLS**). |
| **ENABLE_TRACES** | Enable logging / tracing in the sources. |

The preprocessor defined symbols are set:
- In `Makefile` or `CMakeList.txt` files.
- Directly in the project property of _Microsoft Visual Studio_ or _Eclipse_ IDE.
- When set settings in depending on configurations in [user.props](https://github.com/aregtech/areg-sdk/blob/master/conf/msvc/user.props), [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) or [user.mk](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk) depending on the toolchain that developer is going to use.

Bellow is a quick description of preprocessor directives and settings.

## POSIX define

The **POSIX** define (same as **_POSIX**) is set to compile the **AREG Framework** sources with _POSIX API_ and it is compiler dependent. The **POSIX** define is set for all compilers, except _Microsoft Visual C++_, which is compiling sources with _Win32 API_. The define is set either direct or indirect via user configuration file. The preprocessor directives **POSIX** and **WINDOWS** are mutually excluded, and only one should be set.

#### POSIX build in `cmake`

For `cmake` the **POSIX** preprocessor define is set indirectly when compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file is specified:
```cmake
# Set the compiler here. Possible settings: "gcc", "g++", "cl", "clang++-13"
# Can set compiler full path.
set(CMAKE_CXX_COMPILER "gcc")
set(CMAKE_C_COMPILER "gcc")
```
The `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` variables may have different values. For example, it can be `set(CMAKE_CXX_COMPILER "g++")` and `set(CMAKE_C_COMPILER "gcc")`, but they should have same [compiler ID](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_ID.html).

For all compilers, except Microsoft Visual C++ (`MSVC`) compiler `cl`, automatically it is set **POSIX** preprocessor define symbol. Currently the compilation is tested with following compilers: `GNU`, `Clang` and `MSVC`. 

#### POSIX build in `make`

For `make` currently only **POSIX** preprocessor define is set, because _Microsoft Visual C++_ in `Makefile` is not supported yet.

#### POSIX build in `Microsoft Visual Studio`

In _Microsoft Visual Studio_ _POSIX_ preprocessor define is set only if instead of native _solution_ and _project_ files, compile sources using `cmake` and `CMakeList.txt`. The **POSIX** preprocessor define is set in same way as in [`cmake` build](#posix-build-in-cmake) and depends on selected compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake).

#### POSIX build in `Visual Studio Code`

In _Visual Studio Code_ the sources are compiled using `cmake` and `CMakeLists.txt`. The **POSIX** preprocessor define is set in same way as in [`cmake` build](#posix-build-in-cmake) when setting compiler in the [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file not equal to _Microsoft Visual C++_.

#### POSIX in `Eclipse`

In **Eclipse** the **POSIX** (same as __POSIX_) preprocessor define is set directly in each project settings: select a project in `Project explorer` ==> mouse right click ==> in pop-up menu select `Properties` ==> `C/C++ Build` ==> `Settings` as it is show in the screenshot:

<div>
<img align="center" src="https://user-images.githubusercontent.com/49253642/203653316-1ce15b88-bdfb-4b22-8098-57fc41b95dcc.png" alt="Preprocessor defined symbols in Eclipse" style="width:25%;height:25%"/><br/><br/>
</div>

## WINDOWS define

The **WINDOWS** define (same as **_WINDOWS**) is set to compile the **AREG Framework** sources with _Win32 API_ and it is compiler dependent. The **WINDOWS** define is set only if sources are compiled with _Microsoft Visual C++_ compiler, in all other cases avoid define **WINDOWS**. The preprocessor define symbols **WINDOWS** and **POSIX** are mutually excluded, and only one should be set.

#### WINDOWS build in `cmake`

For `cmake` the **WINDOWS** preprocessor define is set indirectly when compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file is specified. Only for _Microsoft Visual C++` (`MSVC`) compiler the **WINDOWS** preprocessor define symbol is set as it is shown in this example:
```cmake
# Set the compiler here. Possible settings: "gcc", "g++", "cl", "clang++-13"
# Can set compiler full path.
set(CMAKE_CXX_COMPILER "cl")
set(CMAKE_C_COMPILER "cl")
```

#### WINDOWS build in `make`

Currently `Makefile` is not supporting _Microsoft Visual C++_ (`MSVC`) compiler, so that currently **WINDOWS** preprocessor define is not possible.

#### WINDOWS build in `Microsoft Visual Studio`

In **Microsoft Visual Studio** the source codes are possible to compile in 2 ways: using `areg-sdk.sln` Visual Studio Solution file or using `CMakeLists.txt` file in the `areg-sdk` root folder.

The build with `areg-sdk.sln` supports only **WINDOWS** build and the preprocessor define is set in the [project.props](https://github.com/aregtech/areg-sdk/blob/master/conf/msvc/project.props) file:
```xml
    <PropertyGroup Label="UserMacros">
        <ProjectIncludes>$(SrcInc);$(ProjectSourceDir);$(ProjectDevDir);$(ProjectGeneratedDir);$(ProjectDir);</ProjectIncludes>
        <ProjectCommonDefines Condition="'$(Platform)'=='Win32'">
            $(ProjectPreprocessorDefines);$(UserPreprocessorDefines);$(ThirdPreprocessorDefines);_WINDOWS;
        </ProjectCommonDefines>
        <ProjectCommonDefines Condition="'$(Platform)'=='x64'"  >
            $(ProjectPreprocessorDefines);$(UserPreprocessorDefines);$(ThirdPreprocessorDefines);_WINDOWS;
        </ProjectCommonDefines>
    </PropertyGroup>
```
Another way to compile with **WINDOWS** define is similar to [cmake build](#windows-build-in-cmake) when setting _Microsoft Visual C++_ compiler in the [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file.

#### WINDOWS build in `Visual Studio Code`

In _Visual Studio Code_ the sources are compiled using `cmake` and `CMakeLists.txt`. The **WINDOWS** preprocessor define is set in same way as in [`cmake` build](#windows-build-in-cmake) when setting _Microsoft Visual C++_ compiler in the [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file.

#### WINDOWS build in `Eclipse`

Currently **WINDOWS** build in Eclipse is not supported.

## DEBUG and NDEBUG defines

The **DEBUG** and **NDEBUG** preprocessor define symbols are mutually excluding. They specify configuration build of source codes. By specifying **DEBUG** preprocessor define the sources are compiled with Debug (with no optimizations) configuration. By specifying **NDEBUG** preprocessor define the sources are compiled with Release (with optimizations) configuration.

#### DEBUG and NDEBUG build in `cmake`

In `cmake` the **DEBUG** and **NEBUG** preprocessor defines are set when specify the value of `Config` variable in [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file:
```cmake
# Set build configuration here.
# Set "Debug" for debug and "Release" for release build
set(Config "Debug")
# set(Config "Release")
```

#### DEBUG and NDEBUG build in `make`
In `make` the **DEBUG** and **NDEBUG** preprocessor defines are set when specify the value of `Config` variable in [user.mk](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk) file:
```make
# Modify the 'Config' to change the Configuration
# This sets "Release" or "Debug" configuration of builds
Config := Debug
# Config := Release
```

#### DEBUG and NDEBUG build in `Microsoft Visual Studio`

In _Microsoft Visual Studio_ the various build configurations are set in the [areg-sdk.sln](https://github.com/aregtech/areg-sdk/blob/master/areg-sdk.sln) file. When open `areg-sdk.sln` file, the developer should select the configuration in _Configuration Manager_ or in the Toolbar:
<br/>
<div>
<img align="center" src="https://user-images.githubusercontent.com/49253642/204082843-7838d732-db55-4547-8909-7f0c476c9e13.png" alt="Select configuration in Microsoft Visual Studio"/><br/><br/>
</div>

Another way is to use `cmake` in _Microsoft Visual Studio_. In this case the Debug (**DEBUG** define) and Release (**NDEBUG** define) configurations are set in the same way as it is described in the [DEBUG and NDEBUG build in `cmake`](#debug-and-ndebug-build-in-cmake).

#### DEBUG and NDEBUG build in `Visual Studio Code`

In _Visual Studio Code_ the Debug (**DEBUG** define) and Release (**NDEBUG** define) configurations are set in the same way as it is described in the [DEBUG and NDEBUG build in `cmake`](#debug-and-ndebug-build-in-cmake).

#### DEBUG and NDEBUG build in `Eclipse`

The _DEBUG_ and _NDEBUG_ directives indicate the build configuration. In `user.cmake` this setting is set by `set(Config "Debug")` and in `user.mk` file it is set by `Config := Debug`.
 
**EXP_AREG_LIB, EXP_AREG_DLL, IMP_AREG_LIB and IMP_AREG_DLL**

This preprocessor directives indicate whether the `areg` library is compiled as _shared_ or _static_ library, and whether the application should be linked with _shared_ or _static_ `areg` library. In `user.cmake` file this setting are set by `set(areg "shared")` and in `user.mk` it is set by `areg := shared`.

**ENABLE_TRACES**

This preprocessor directive is directly set and it indicates whether the sources are compiled with enabled or disabled logs. If logs are enabled, i.e. the sources are compile with `ENABLE_TRACES` option, the sources are contain logs that can be used to log messages. Otherwise, the logs are not included in the builds and application will not log messages.

