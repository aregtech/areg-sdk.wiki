The Windows users still can compile the code under Linux using **WSL** (Windows Subsystem for Linux). Here we describe step by step WSL setup and compilation.

## Install Linux distribution

The Windows Subsystem for Linux (WSL) lets developers install a Linux distribution (such as Ubuntu, OpenSUSE, Kali, Debian, Arch Linux, etc) and use Linux applications, utilities, and Bash command-line tools directly on Windows (Windows 10 version 2004 and higher).

The steps by step manual installation of WSL is described [here](https://learn.microsoft.com/en-us/windows/wsl/install-manual). We assume that you already have installed WSL on your machine, so that here is step by step description of updating WSL, installing required packages, cloning and compiling.

### Step 1: Update WSL

You might want to update your current WSL version to the latest. Open Windows Terminal and type this in command line to use WSL2 version:
```batch
wsl --install --web-download
wsl --set-default-version 2

```

 ### Step 2: Install 