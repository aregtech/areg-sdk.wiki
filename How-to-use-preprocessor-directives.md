AREG SDK uses a few preprocessor defined symbols to set to compile framework and applications.

## Preprocessor defined symbols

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

### POSIX define

The **POSIX** define (same as **_POSIX**) is set to compile the **AREG Framework** sources with _POSIX API_ and it is compiler dependent. The **POSIX** define is set for all compilers, except _Microsoft Visual C++_, which is compiling sources with _Win32 API_. The define is set either direct or indirect via user configuration file. The preprocessor directives **POSIX** and **WINDOWS** are mutually excluded, and only one should be set.

#### POSIX build in `cmake`

For `cmake` the **POSIX** preprocessor define is set indirectly when compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file is specified:
```cmake
# Set the compiler toolset here.
# Set full path if compiler cannot call from command line.
set(CToolset "gcc")
set(CppToolset "g++")
```
These are identical settings for `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` variables.

#### POSIX build in `make`

For `make` currently only **POSIX** preprocessor define is set, because _Microsoft Visual C++_ in `Makefile` is not supported yet.

#### POSIX build in `Microsoft Visual Studio`

In _Microsoft Visual Studio_ _POSIX_ preprocessor define is set only if instead of native _solution_ and _project_ files, compile sources using `cmake` and `CMakeList.txt`. The **POSIX** preprocessor define is set in same way as in [`cmake` build](#posix-build-in-cmake) and depends on selected compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake).

#### POSIX build in `Visual Studio Code`

In _Visual Studio Code_ the sources are compiled using `cmake` and `CMakeList.txt`. The **POSIX** preprocessor define is set in same way as in [`cmake` build](#posix-build-in-cmake) and depends on selected compiler in [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake).

#### POSIX in `Eclipse`

In **Eclipse** the **POSIX** (same as __POSIX_) preprocessor define is set directly in each project settings: select a project in `Project explorer` ==> mouse right click ==> in pop-up menu select `Properties` ==> `C/C++ Build` ==> `Settings` as it is show in the screenshot:

<img align="center" src="https://user-images.githubusercontent.com/49253642/203653316-1ce15b88-bdfb-4b22-8098-57fc41b95dcc.png" alt="Preprocessor defined symbols in Eclipse" style="width:50%;height:50%"/><br/><br/>

### WINDOWS define

The **WINDOWS** define (same as **_WINDOWS**) is set to compile the **AREG Framework** sources with _Win32 API_ and it is compiler dependent. The **WINDOWS** define is set only if sources are compiled with _Microsoft Visual C++_ compiler, in all other cases avoid define **WINDOWS**. The preprocessor directives **WINDOWS** and **POSIX** are mutually excluded, and only one should be set.

-----------

I'm here....

The **POSIX** and **WINDOWS** defined symbols indicate whether the projects are compile with _POSIX_ or _Win32_ API. The **WINDOWS** defined symbols should be set only if compile with **Microsoft Visual C++** compiler. In all other cases it should be **POSIX**. The **WINDOWS** and **POSIX** defined symbols are either set directly in the project settings of indirectly in user configuration files. 

In **Microsoft Visual Studio** IDE only the _WINDOWS_ (identical to __WINDOWS_) preprocessor define is set in [project.props](https://github.com/aregtech/areg-sdk/blob/master/conf/msvc/project.props) file and used by all projects to compile with _Microsoft Visual C++_ compiler.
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

In **Eclipse** IDE only the _POSIX_ (identical to __POSIX_) is set in the project properties: 

For `cmake` tool the preprocessor defined symbols _POSIX_ and _WINDOWS_ may vary, depending which compiler was chosen. The compiler is selected in the [user.cmkae](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file and only for `MSVC` compiler the configuration defines _WINDOWS_, while for all other cases it is _POSIX_.
```cmake
# Set the compiler toolset here.
# Set full path if compiler cannot call from command line.
set(CToolset "gcc")
set(CppToolset "g++")
```

For `make` tool the preprocessor defined symbol _POSIX_ automatically is set when select the compiler in the [user.mk](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk) file.

In **Microsoft Visual Studio** and and **Eclipse** projects the preprocessor directives are already set. The `Makefile` files are used to compile with `make` and it currently supports only **POSIX**. The directive can vary in `CMakeLists.txt`, because it can be used by various tools and compilers. The preprocessor directive in CMakeLists.txt` are set automatically when set _toolset_ in [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake).

In `CMake` and `Make` these directives are automatically set when the compiler is selected. For example, in `user.cmake` file the settings `set(CToolset "gcc")` and `set(CppToolset "g++")`, and in `user.mk` file the setting `Toolset := g++` specify the compiler and the _POSIX_ API.

**DEBUG and NDEBUG directives**

The _DEBUG_ and _NDEBUG_ directives indicate the build configuration. In `user.cmake` this setting is set by `set(Config "Debug")` and in `user.mk` file it is set by `Config := Debug`.
 
**EXP_AREG_LIB, EXP_AREG_DLL, IMP_AREG_LIB and IMP_AREG_DLL**

This preprocessor directives indicate whether the `areg` library is compiled as _shared_ or _static_ library, and whether the application should be linked with _shared_ or _static_ `areg` library. In `user.cmake` file this setting are set by `set(areg "shared")` and in `user.mk` it is set by `areg := shared`.

**ENABLE_TRACES**

This preprocessor directive is directly set and it indicates whether the sources are compiled with enabled or disabled logs. If logs are enabled, i.e. the sources are compile with `ENABLE_TRACES` option, the sources are contain logs that can be used to log messages. Otherwise, the logs are not included in the builds and application will not log messages.

