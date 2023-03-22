Chances are, you are a Windows user who is looking to use a Linux command line for development. This is the guide to help you get situated.

## Main Options
A. Installing an **SSH Client** w/ **HuskyOnNet** (ex. PuTTY) to connect with Analysis. Analysis is the computer that the Andor camera is connected to. While this route gives access to testing with Andor directly, a user needs an account on Analysis itself. This may not be readily available. However, contact AUEG for setting up an SSH client if you are interested regardless.

B. Installing the Windows Subsystem for Linux (WSL). This route is the route that will be covered in this page. WSL allows quick access to a Linux environment if you are a Windows User. However, the main downside is that you will lack access to readily-available testing with the Andor Camera. We hope to remedy this by designing a "dummy server."

## Installing WSL
- More information available on this [guide provided by Microsoft Docs.](https://docs.microsoft.com/en-us/windows/wsl/install)

1. In the Windows menu, search "Turn Windows features on or off." There will be a box to check that enables WSL. After turning on the option, Windows will ask you to restart. [More information](https://windowsloop.com/enable-wsl-windows-10-home/)

2. Install Ubuntu WSL on the [Microsoft Store](https://www.microsoft.com/en-us/p/ubuntu/9pdxgncfsczv?activetab=pivot:overviewtab). You might wonder why there are multiple versions of WSL in the store. They are simply different flavors and releases of WSL. For consistency, select **Ubuntu by Canonical Group Limited** (NOT Ubuntu 20.04 LTS, 18.04, etc. Just **Ubuntu.**)

3. Open up the Ubuntu WSL. A terminal/CLI should appear. 

4. Run the following commands. These update the repositories that Ubuntu pulls from + install relevant dependencies for developing:
```
$ sudo apt-get update
$ sudo apt-get install make g++
```
5. Follow this [guide from Microsoft Docs](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl#install-nvm-nodejs-and-npm) to install nvm, node.js, and npm into your WSL environment.

6. Follow the [next guide](https://learn.microsoft.com/en-us/windows/dev-environment/javascript/nodejs-on-wsl#install-visual-studio-code) to install and configure VS Code for use with the WSL environment. We also recommend picking up the WSL extension for VS Code in the guide, as well as the Python extension. The WSL extension allows you to run VS Code with the Ubuntu WSL environment we set up by clicking on the green bottom left button in the VS Code window.

## Installing Anaconda

1. Download the latest installer for [Anaconda](https://www.anaconda.com/products/distribution). Despite being on Windows, select the **Linux** "64-Bit (x86) Installer." The download should be a shell script (with an extension `.sh`), presumably in the `Downloads/` folder.

2. In the Ubuntu WSL terminal, access the script by issuing the following command: 
```
$ bash /mnt/c/Users/<USERNAME>/Downloads/<Anaconda-Script-Name>.sh
```
- The phrases in `<>` should be replaced with the actual names.

3. Follow the prompts provided by the `.sh` script.

4. You are now ready to follow this guide: [Setting up Development Environment for Pybind11](https://github.com/UWMRO/Instruments/wiki/Common-Project-Development-Procedures#setting-up-development-environment-for-pybind11)

