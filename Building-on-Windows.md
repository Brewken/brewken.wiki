# Introduction
There are potentially several options for how you build on Windows.  The instructions here are intended to keep things simple for a Linux developer who is supporting Windows as a secondary build platform.  If Windows is your primary build platform, and you already have compilers and other tools installed, you will probably want to get things working a slightly different way (eg using MSVC rather than gcc).  

# Qt
First, you'll need to install some core parts of the Qt framework.  The easiest thing is to download an [online installer](https://www.qt.io/download-qt-installer), which requires you to create/have a (free) Qt Account.  (Alternatively, if you really want, you can download the [source code](https://www.qt.io/offline-installers) and build it from scratch, but instructions for how to do this are outside the scope of this wiki!)

Qt comes with all sorts of options and add-ons, but fortunately you have a fair amount of control over how much is actually downloaded and installed.  When you get to the "Installation Folder" step of the installer, we recommend you install the most recent LTS version of Qt.  Within this you can choose all sorts of sub-options, most of which you don't need.  If you follow the remaining instructions on this page, and if you are not primarily building on Windows, you just need the MinGW subcomponents of Qt (32-bit and 64-bit).  You _don't_ need any of the things under "Developer and Designer Tools", not even MinGW itself.  This is because there are other, better, ways described below to install what you need (because what Qt offers in its installer is not sufficient).

TBD: OR try `pacman -S --needed mingw-w64-x86_64-qt5`

# MSYS2
In the interests of simplicity, we suggest you next download and install [MSYS2](https://www.msys2.org/).  In and of itself, it isn't needed for building Brewken, but it makes installing and updating all the rest of the required tools a lot easier, including by virtue of providing a package manager (Pacman) and a repository of over 2000 pre-built packages.

Download and install the latest MSYS2 installer.  At the end, when you run it, you will be in the [Mintty](https://mintty.github.io/) command line terminal.  You rest of this guide tell you how to execute commands in this terminal to install the remaining tools you need.

## Update the package database and base packages
This is the short version of the instructions on the [MSYS2 home page](https://www.msys2.org/):
* In Mintty, enter the command `pacman -Syu` and enter `Y` to the question about installing
* Close the Mintty terminal and open a new one by selecting "MSYS2 MSYS" from the Windows Start menu
* In the new Mintty, enter the command `pacman -Su` and, if prompted, enter `Y` to the question about installing.  (Do not worry if it says there is nothing to do.  Just proceed with the steps below.)

In case you're wondering, the --needed flag below just stops packages being reinstalled if they're already installed.  Also, if you want to, you can combine all the commands below in the obvious way to install everything in one go.

# MinGW & GCC
[MinGW](http://mingw-w64.org/) provides a way to use the GCC compiler and related tools on Windows.
Use the following command to install from Mintty:
```
pacman -S --needed base-devel mingw-w64-x86_64-toolchain gcc
```

# CMake
[CMake](https://cmake.org/) is the build system used by Brewken (and Brewtarget).
Use the following command to install from Mintty:
```
pacman -S --needed cmake
```
# Git
No prizes for guessing why you need this.  Use the following command to install from Mintty:
```
pacman -S --needed git
```
# Xerces & Xalan
We use these for processing XML, as the built-in XML support in Qt is a bit minimalist.  (See comments in the code for more detail.)  Use the following command to install from Mintty:
```
pacman -S --needed mingw-w64-x86_64-xerces-c mingw-w64-x86_64-xalan-c
```
# Boost
Currently used for logging stack traces, and planned to be used for supporting BeerJSON.  Use the following command to install from Mintty:
```
pacman -S --needed mingw-w64-x86_64-boost
```
# Doxygen
Used for generating code documentation from source code comments.  Use the following command to install from Mintty:
```
pacman -S --needed doxygen
```