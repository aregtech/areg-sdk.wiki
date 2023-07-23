<h1 align="center" style="display: block; font-size: 2.5em; font-weight: bold; margin-block-start: 1em; margin-block-end: 1em;">
<a name="logo" href="https://www.aregtech.com"><img align="center" src="https://github.com/aregtech/areg-sdk/raw/master/docs/img/areg-sdk-1280x360px-logo.png" alt="AREG SDK Home" style="width:100%;height:100%"/></a>
  <br /><br /><strong>AREG SDK pages</strong>
</h1>

[**AREG (Automated Real-time Event Grid) Framework**](https://github.com/aregtech/areg-sdk) is a cutting-edge interface-centric solution designed to facilitate real-time asynchronous communication in distributed and mist-computing environments. This framework enables connected Things to interact and offer services, functioning akin to lightweight distributed servers. The communication engine powering the AREG Software Development Kit (SDK) is built upon the Object Remote Procedure Call (ORPC) protocol. At the heart of the AREG SDK lies the AREG Framework, which comprises various software components and tools.

The Wiki pages serve as comprehensive resources, providing detailed descriptions of the AREG SDK framework, along with practical examples and a range of accompanying tools.

## Quick links ![](https://github.com/aregtech/areg-sdk/raw/master/docs/img/pin.svg)

> 💡 The *Quick links* refer only to the valid and complete documents. The other documents are under construction. 

1. [Clone source codes](https://github.com/aregtech/areg-sdk/wiki/01.-Clone-source-codes)
    - [Clone sources](https://github.com/aregtech/areg-sdk/wiki/01.-Clone-source-codes#clone-sources)
    - [Content](https://github.com/aregtech/areg-sdk/wiki/01.-Clone-source-codes#content)
2. [Preprocessor define symbols](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols)
    - [POSIX](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#posix-define)
    - [WINDOWS](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#windows-define)
    - [DEBUG and NDEBUG](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#debug-and-ndebug-defines)
    - [EXP_AREG_DLL and EXP_AREG_LIB](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#exp_areg_dll-and-exp_areg_lib-defines)
    - [IMP_AREG_DLL and IMP_AREG_LIB](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#imp_areg_dll-and-imp_areg_lib-defines)
    - [AREG_EXTENDED](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#areg_extended-define)
    - [AREG_LOGS](https://github.com/aregtech/areg-sdk/wiki/02.-Preprocessor-define-symbols#areg_logs-define)
3. [Software build](https://github.com/aregtech/areg-sdk/wiki/03.-Software-build)
    - [Build with CMake](https://github.com/aregtech/areg-sdk/wiki/03.-Software-build#build-with-cmake-cmakeliststxt)
    - [Build with Make](https://github.com/aregtech/areg-sdk/wiki/03.-Software-build#build-with-make-makefile)
    - [Build with MSBuild](https://github.com/aregtech/areg-sdk/wiki/03.-Software-build#build-with-msbuild-areg-sdksln)
    - [Build with IDEs](https://github.com/aregtech/areg-sdk/wiki/03.-Software-build#build-with-ides)
4. [Build with Windows Subsystem for Linux](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL))
    - [Install Linux distribution](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#install-linux-distribution)
    - [Troubleshooting WSL update](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#troubleshooting-wsl-update)
    - [Install build tools in WSL](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#install-build-tools-in-wsl)
    - [AREG SDK clone in WSL](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#areg-sdk-clone-in-wsl)
    - [Compile AREG SDK in WSL](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#compile-areg-sdk-in-wsl)
    - [Run applications](https://github.com/aregtech/areg-sdk/wiki/04.-Build-with-Windows-Subsystem-for-Linux-(WSL)#run-applications)
5. [AREG Logging System](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System)
    - [Compile-Time Log Enabling](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System#compile-time-log-enabling)
    - [Log Activation and Deactivation](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System#log-activation-and-deactivation)
    - [Scopes and Logs](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System#scopes-and-logs)
    - [Logging Configuration](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System#logging-configuration)
    - [Logging Syntax](https://github.com/aregtech/areg-sdk/wiki/05.-AREG-Logging-System#logging-syntax)
6. [AREG Multicast Router](https://github.com/aregtech/areg-sdk/wiki/06.-Message-Router)
    - [Router Setup](https://github.com/aregtech/areg-sdk/wiki/06.-Message-Router#router-setup)
    - [Router Configuration](https://github.com/aregtech/areg-sdk/wiki/06.-Message-Router#router-configuration)
    - [Connection Initialization](https://github.com/aregtech/areg-sdk/wiki/06.-Message-Router#connection-initialization)
7. [Persistence Syntax](https://github.com/aregtech/areg-sdk/wiki/07.-Persistence-Syntax)
8. [Setup a Project](https://github.com/aregtech/areg-sdk/wiki/08.-Setup-a-project)
    - [Integration Guide of AREG Framework](https://github.com/aregtech/areg-sdk/wiki/08.-Setup-a-project#integration-guide-of-areg-framework)
    - [Demo Project](https://github.com/aregtech/areg-sdk/wiki/08.-Setup-a-project#demo-project)

---
