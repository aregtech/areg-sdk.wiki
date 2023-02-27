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
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/203653316-1ce15b88-bdfb-4b22-8098-57fc41b95dcc.png" alt="Preprocessor defined symbols in Eclipse" width="50%" height="50%"/ -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-posix.png" alt="Preprocessor defined symbols in Eclipse" width="50%" height="50%"/>
<br/><br/>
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

In `cmake` the **DEBUG** and **NEBUG** preprocessor defines are set when specify the value of `Config` variable in the [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake) file:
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
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/204082843-7838d732-db55-4547-8909-7f0c476c9e13.png" alt="Select configuration in Microsoft Visual Studio" / -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/msvc-debug-toolbar.png" alt="Select configuration in Microsoft Visual Studio" />
<br/><br/>
</div>

Another way is to use `cmake` in _Microsoft Visual Studio_. In this case the Debug (**DEBUG** define) and Release (**NDEBUG** define) configurations are set in the same way as it is described in the [DEBUG and NDEBUG build in `cmake`](#debug-and-ndebug-build-in-cmake).

#### DEBUG and NDEBUG build in `Visual Studio Code`

In _Visual Studio Code_ the Debug (**DEBUG** define) and Release (**NDEBUG** define) configurations are set in the same way as it is described in the [DEBUG and NDEBUG build in `cmake`](#debug-and-ndebug-build-in-cmake).

#### DEBUG and NDEBUG build in `Eclipse`

In _Eclipse_ the Debug (**DEBUG** define) and Release (**NDEBUG** define) configurations are set in the project files (`.project`). To switch between configurations use the _Configuration Manager_: select a project ==> mouse right click ==> select _Build Configurations_ in pop-up menu ==> either switch configurations via _Set Active_ menu or click _Manage..._ menu to open _Configuration Manager_ and set active the desired configuration:
<br/>
<div>
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/204092265-439ea9d0-c167-441b-952b-6e823e0d5dcb.png" alt="Eclipse project Configuration Manager" / -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-manage-configuration.png" alt="Eclipse project Configuration Manager" />
<br/><br/>
</div>

## `EXP_AREG_DLL` and `EXP_AREG_LIB` defines

The **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor define symbols are relevant only to _AREG Framework_, and are set depending whether the framework is compiled as a _shared_ or _static_ library. These defines are required to export symbols, so that the target executable can import classes and functions properly. The define symbols are set either directly in the `areg` project or indirect when specify the library type in configuration file. The **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor defines are mutually excluded and only one should be set.

> 💡 Identical to **EXP_AREG_DLL** and **EXP_AREG_LIB** there are preprocessor defines **EXPORT_SHARED_SYMBOLS** and **EXPORT_STATIC_SYMBOLS** that may meet in configurations of the projects.

#### EXP_AREG_DLL and EXP_AREG_LIB in `cmake`

In `cmake` the **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor define symbols are set indirectly when specify the _AREG Framework_ type in the [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake#L12) file:
```cmake
# Set the AREG library type to compile.
# Set "static" for static and "shared" for shared library
set(areg "shared")
```
In this example, the _AREG Framework_ is compiled as a _shared_ library, so that the configuration automatically sets **EXP_AREG_DLL** define. In case of _static_ library, the configuration sets **EXP_AREG_LIB**. The **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor defines are mutually excluded.

#### EXP_AREG_DLL and EXP_AREG_LIB in `make`

In `make` the **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor define symbols are set indirectly when specify the AREG Framework type in the [user.mk](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk#L41) file:
```make
# Target settings. Modify 'areg' to the compile target build
# This compiles areg framework either as "static" or "shared" library
# areg   := static 
areg    := shared
```
In this example, the AREG Framework is compiled as a _shared_ library, so that the configuration automatically sets **EXP_AREG_DLL** define. In case of _static_ library, the configuration sets **EXP_AREG_LIB**. The **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor defines are mutually excluded.

#### EXP_AREG_DLL and EXP_AREG_LIB in `Microsoft Visual Studio`

In _Microsoft Visual Studio_ the **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor define symbols are set directly in `areg` project if compiled using `areg-sdk.sln` solution file or indirectly if compile using `cmake`.

The direct define is set in the [areg.vcxproj](https://github.com/aregtech/areg-sdk/blob/master/framework/areg.vcxproj#L21) file and in case of _shared_ library, as it is in this example, it should be in combination with the `_USRDLL` preprocessor define.
```xml
<PropertyGroup Label="Configuration">
  <ConfigurationType>DynamicLibrary</ConfigurationType>
</PropertyGroup>
...
<ClCompile>
  <PreprocessorDefinitions>$(ProjectCommonDefines);_USRDLL;EXP_AREG_DLL;%(PreprocessorDefinitions)</PreprocessorDefinitions>
</ClCompile>
```
The [`ConfigurationType`](https://github.com/aregtech/areg-sdk/blob/master/framework/areg.vcxproj#L14) tag of the _project_ file indicates that the binary is compiled as a shared library (_Dynamically Linked Library_ / _DLL_) and the [`PreprocessorDefinitions`](https://github.com/aregtech/areg-sdk/blob/master/framework/areg.vcxproj#L21) specifies the `_USRDLL` and `EXP_AREG_DLL` defines. Make sure that defines are set for both `Debug` and `Release` configuration builds.

Otherwise, if compile as a _static_ library, it should be specified `EXP_AREG_LIB` and `_LIB` preprocessor defines, and the `ConfigurationType` indicates `StaticLibrary` as it is shown in this example:
```xml
<PropertyGroup Label="Configuration">
  <ConfigurationType>StaticLibrary</ConfigurationType>
</PropertyGroup>
...
<ClCompile>
  <PreprocessorDefinitions>$(ProjectCommonDefines);_LIB;EXP_AREG_LIB;%(PreprocessorDefinitions)</PreprocessorDefinitions>
</ClCompile>
```
> 💡 Identical to `IMP_AREG_DLL` is `IMPORT_SHARED_SYMBOLS`, and identical to `IMP_AREG_LIB` is `IMPORT_STATIC_SYMBOLS`.

Another way to change the preprocessor define symbol or library type, use the project _Property_ in _Microsoft Visual Studio_: select the _areg_ project ==> mouse right click ==> select _Properties_ menu in popup menu ==> _Configuration Properties_ ==> _General_ ==> _Configuration Type_. Here select either `Dynamic Library (.dll)` or `Static Library (.lib)`. Change the preprocessor define symbols in _C/C++ _ ==> _Preprocessor_ as it is show in screenshot of _Project Property_ dialog:
<br/>
<div>
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/204106746-7d2dd0ae-af5a-4e7d-a0d6-60e4e3ddeb77.png" alt="MSVS Project property" width="50%" height="50%" / -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/msvc-property-preprocessor.png" alt="MSVS Project property" width="50%" height="50%" />
<br/><br/>
</div>

If in _Microsoft Visual Studio_ compile codes using `cmake`, defines are set in the same way as described in [**EXP_AREG_DLL** and **EXP_AREG_LIB** in `cmake`](#exp_areg_dll-and-exp_areg_lib-in-cmake) chapter, i.e. it depends on `areg` library type.

#### EXP_AREG_DLL and EXP_AREG_LIB in `Visual Studio Code`

In _Visual Studio Code_ the **EXP_AREG_DLL** and **EXP_AREG_LIB** preprocessor define symbols are set in the same way as described in [**EXP_AREG_DLL** and **EXP_AREG_LIB** in `cmake`](#exp_areg_dll-and-exp_areg_lib-in-cmake) chapter, i.e. it depends on `areg` library type.

#### EXP_AREG_DLL and EXP_AREG_LIB in `Eclipse`

In _Eclipse_ the **EXP_AREG_DLL** (same is __EXP_AREG_DLL_) and **EXP_AREG_LIB** (same is __EXP_AREG_LIB_) preprocessor define symbols set directly in the `areg` project: select _areg_ project ==> mouse right click ==> select _Properties_ in the popup menu ==> _C/C++ Build_ ==> _Settings_ ==> _Tool Settings_:
<div>
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/204107260-84b4fb2c-9c23-4296-81d7-84e81b13287a.png" alt="Eclipse Project Preprocessor Settings" width="50%" height="50%" / -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-property-preprocessor.png" alt="Eclipse Project Preprocessor Settings" width="50%" height="50%" />
<br/><br/>
</div>

The library type can be changed in the _Build Artifact_ tab of the same dialog. In this example, `areg` project is compiled as a static library with extension `a` and prefix `lib`, i.e. on output in file system it has name `libareg.a`
<div>
<!-- img align="center" src="https://user-images.githubusercontent.com/49253642/204107354-278ae20b-4cfe-41df-b6ed-44032c48a39a.png" alt="Eclipse Project build artifact" width="50%" height="50%" / -->
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-property-build_artifact.png" alt="Eclipse Project build artifact" width="50%" height="50%" />
<br/><br/>
</div>

## `IMP_AREG_DLL` and `IMP_AREG_LIB` defines

The **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor define symbols are relevant to applications that use _AREG Framework_, and does not have impact when compile _AREG Framework_ and are set depending whether the application is linked with a _shared_ or _static_ library of _AREG Framework_. These defines are required to import symbols from the framework library. The define symbols are either set directly in the application projects or indirect when specify the library type in configuration file. The **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor defines are mutually excluded and only one should be set in the project. Before linking, the _AREG Framework_ should be compiled either as _shared_ or _static_ library, which is described in [previous chapter](#exp_areg_dll-and-exp_areg_lib-defines). 

> 💡 Identical to **IMP_AREG_DLL** and **IMP_AREG_LIB** there are preprocessor defines **IMPORT_SHARED_SYMBOLS** and **IMPORT_STATIC_SYMBOLS** that may meet in configurations of the projects.

#### IMP_AREG_DLL and IMP_AREG_LIB in `cmake`

In `cmake` the **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor define symbols are set indirectly when specify the _AREG Framework_ type in the [user.cmake](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake#L12) file:
```cmake
# Set the AREG library type to compile.
# Set "static" for static and "shared" for shared library
set(areg "shared")
```
In this example, all applications are linked with shared library of _AREG Framework_, which will be compiled as a _shared_ library, so that, the **IMP_AREG_DLL** is a define for all application and the **EXP_AREG_DLL** is a define for the _AREG Framework_. In case of _static_ library, the **IMP_AREG_LIB** is a define for application and the **EXP_AREG_LIB** is for _AREG Framework_. The **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor defines are mutually excluded.

#### IMP_AREG_DLL and IMP_AREG_LIB in `make`

In `make` the **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor define symbols are set indirectly when specify the _AREG Framework_ type in the [user.mk](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk#L41) file:
```make
# Target settings. Modify 'areg' to the compile target build
# This compiles areg framework either as "static" or "shared" library
# areg   := static 
areg    := shared
```
In this example, all applications are linked with shared library of _AREG Framework_, which will be compiled as a _shared_ library, so that, the **IMP_AREG_DLL** is a define for all application and the **EXP_AREG_DLL** is a define for the _AREG Framework_. In case of _static_ library, the **IMP_AREG_LIB** is a define for application and the **EXP_AREG_LIB** is for _AREG Framework_. The **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor defines are mutually excluded.

#### IMP_AREG_DLL and IMP_AREG_LIB in `Microsoft Visual Studio`

In _Microsoft Visual Studio_ the **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor define symbols are set directly in the applications (for example, the [`mcrouter`](https://github.com/aregtech/areg-sdk/blob/master/framework/mcrouter.vcxproj) if compiled using `areg-sdk.sln` solution file or indirectly if compile using `cmake`.

As an example, the `mcrouter` uses the _AREG Framework_, so that it imports the symbols. The direct define is set in the [mcrouter.vcxproj](https://github.com/aregtech/areg-sdk/blob/master/framework/mcrouter.vcxproj#L21) file.
```xml
<PropertyGroup Label="Configuration">
    <ConfigurationType>Application</ConfigurationType>
</PropertyGroup>
...
<ClCompile>
  <PreprocessorDefinitions>IMPORT_SHARED_SYMBOLS;%(PreprocessorDefinitions)</PreprocessorDefinitions>
</ClCompile>
```
> 💡 The `IMPORT_SHARED_SYMBOLS` is same as `IMP_AREG_DLL`.

The [`ConfigurationType`](https://github.com/aregtech/areg-sdk/blob/master/framework/mcrouter.vcxproj#L14) tag of the _project_ file indicates that the binary is compiled as an application and the [`PreprocessorDefinitions`](https://github.com/aregtech/areg-sdk/blob/master/framework/mcrouter.vcxproj#L21) specifies the `IMPORT_SHARED_SYMBOLS` and `EXP_AREG_DLL` defines. Make sure that defines are set for both `Debug` and `Release` configuration builds.

Another way to change the preprocessor define symbol to export symbols is to use the project _Property_ in _Microsoft Visual Studio_: select a project that uses _AREG Framework_ ==> mouse right click ==> select _Properties_ menu in popup menu ==> _Configuration Properties_ ==> _C/C++ _ ==> _Preprocessor_ as it is show in screenshot of _Project Property_ dialog:
<br/>
<div>
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/mcrouter-property-preprocessor.png" alt="MSVS Project preprocessor property" width="50%" height="50%" />
<br/><br/>
</div>

If in _Microsoft Visual Studio_ compile codes using `cmake`, defines are set in the same way as described in [**IMP_AREG_DLL** and **IMP_AREG_LIB** in `cmake`](#imp_areg_dll-and-imp_areg_lib-in-cmake) chapter, i.e. it depends on the `areg` library type.

#### IMP_AREG_DLL and IMP_AREG_LIB in `Visual Studio Code`

In _Visual Studio Code_ the **IMP_AREG_DLL** and **IMP_AREG_LIB** preprocessor define symbols are set in the same way as described in [**IMP_AREG_DLL** and **IMP_AREG_LIB** in `cmake`](#imp_areg_dll-and-imp_areg_lib-in-cmake) chapter, i.e. in depends on `areg` library type.

#### IMP_AREG_DLL and IMP_AREG_LIB in `Eclipse`

In _Eclipse_ the **IMP_AREG_DLL** (same is __IMP_AREG_DLL_) and **IMP_AREG_LIB** (same is __IMP_AREG_LIB_) preprocessor define symbols set directly in the `areg` project: select a project that uses _AREG Framework_ ==> mouse right click ==> select _Properties_ in the popup menu ==> _C/C++ Build_ ==> _Settings_ ==> _Tool Settings_:
<div>
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-mcrouter-property-tool_settings-preprocessor.png" alt="Eclipse Project Tool Settings to set Preprocessor defines" width="50%" height="50%" />
<br/><br/>
</div>
Then the project should be linked with the library. In the same dialog should specify the `areg` library. In this example, the application `mcrouter` is linked with static `areg` library: 
<div>
<img align="center" src="https://raw.githubusercontent.com/aregtech/aregtech/main/wiki/areg-sdk/define/eclipse-mcrouter-property-tool_settings-link.png" alt="Eclipse Project Tool Settings to Link libraries" width="50%" height="50%" />
<br/><br/>
</div>

## `ENABLE_TRACES` define

The `ENABLE_TRACES` preprocessor define symbol is used to indicate whether the binaries should be compiled with enabled logging or not. If this define is not set, the application will make no logs. Otherwise, the developer can configure [`log.init`](https://github.com/aregtech/areg-sdk/blob/master/framework/areg/resources/log.init) file to have logs during runtime.

The `ENABLE_TRACES` preprocessor define symbols are set in the user configuration files.

1. In `cmake`, it is defined in the [`user.cmake`](https://github.com/aregtech/areg-sdk/blob/master/conf/cmake/user.cmake#L30) file:
```cmake
# Set user or project specific defines here or keep empty.
# By default it is compile with enabled logging --> "-DENABLE_TRACES"
set(UserDefines "-DENABLE_TRACES")
```
2. In `make`, it is defined in the [`user.mk`](https://github.com/aregtech/areg-sdk/blob/master/conf/make/user.mk#L77) file:
```make
# User can set specific preprocessor define symbols.
# The 'ENABLE_TRACES' enables logs in the binaries.
UserDefines     := -DENABLE_TRACES
```
3. In _Microsoft Visual Studio_ it is defined in the [`user.props`](https://github.com/aregtech/areg-sdk/blob/master/conf/msvc/user.props#L48) file:
```xml
<!-- ****************************************************************************************************************************** -->
<!-- Add user preprocessor defines here for Debug and Release builds to set for all projects. By default there are 2 defines:       -->
<!-- ENABLED_TRACES 	: enable compilation with logging; remove if no logging required.                                           -->
<UserPreprocessorDefines Condition="'$(ConfigShortName)'=='Debug'">ENABLE_TRACES;</UserPreprocessorDefines>
<UserPreprocessorDefines Condition="'$(ConfigShortName)'=='Release'">ENABLE_TRACES;</UserPreprocessorDefines>
```
4. In _Visua Studio Code_ it is defined in the same way as for `cmake`.
5. In _Eclipse_ it is defined in the Preprocessor section of project Property.
