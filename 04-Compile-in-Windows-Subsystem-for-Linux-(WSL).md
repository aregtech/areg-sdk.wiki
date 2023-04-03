The Windows users still can compile the code under Linux using **WSL** (Windows Subsystem for Linux). Here we describe step by step WSL setup and compilation.

## Install Linux distribution

The Windows Subsystem for Linux (WSL) lets developers install a Linux distribution (such as Ubuntu, OpenSUSE, Kali, Debian, Arch Linux, etc) and use Linux applications, utilities, and Bash command-line tools directly on Windows (Windows 10 version 2004 and higher).

The steps by step manual installation of WSL is described [here](https://learn.microsoft.com/en-us/windows/wsl/install-manual). We assume that you already have installed WSL on your machine, so that here is step by step description of updating WSL, installing required packages, cloning and compiling.

> 💡 During the installation of WSL you may need to restart your PC several times.

### Step 1: Update WSL

You might want to update your current WSL version to the latest. Open Windows Terminal with Administration rights and type this in command line to use WSL2 version:
```batch
wsl --install --web-download
wsl --set-default-version 2

```
> 💡 You may need to restart your PC.

### Step 2: Install 

Multiple Linux distros are possible to install using WSL, check the list of available distros [here](https://learn.microsoft.com/en-us/windows/wsl/install-manual). Here we focus on installing Ubuntu. Open Windows Terminal with Administration rights and type this in command line to install Ubuntu:
```batch
wsl --install -d ubuntu
```
> 💡 You may need to restart your PC to start and complete the installation of Ubuntu.

After installation of Ubuntu for first time, it will ask the user name and the password. If you want to check your Ubuntu version, in the WSL Terminal type this command:
```bash
lsb_release -a
```

An example of the Ubuntu version:
```
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 22.04.1 LTS
Release:        22.04
Codename:       jammy
```