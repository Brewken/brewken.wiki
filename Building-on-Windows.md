# Introduction
There are potentially several options for how you build on Windows.  The instructions here are intended to keep things simple for a Linux developer who is supporting Windows as a secondary build platform.  If Windows is your primary build platform, and you already have compilers and other tools installed, you will probably want to get things working a slightly different way (eg using MSVC rather than gcc).  

# Qt
First, you'll need to install the Qt framework.  The easiest thing is to download an [online installer](https://www.qt.io/download-qt-installer), which requires you to create/have a (free) Qt Account.  Alternatively, you can download the [source code](https://www.qt.io/offline-installers) and build it from scratch, but instructions for how to build Qt are outside the scope of this wiki!

When you get to the "Installation Folder" step of the installer, we recommend you install the most recent LTS version of Qt.  Within this you can choose all sorts of sub-options, most of which you don't need.  If you follow the remaining instructions on this page, and if you are not primarily building on Windows, you just need the MinGW subcomponents of Qt.  (You don't need any of the things under "Developer and Designer Tools" - or, rather, there are other ways below to install what you do need from this.)

# MSYS2
In the interests of simplicity, we suggest you next download and install [MSYS2](https://www.msys2.org/).  In and of itself, it isn't needed for building Brewken, but it makes installing and updating all the rest of the required tools a lot easier, by virtue of providing a package manager (Pacman) and a repository of over 2000 pre-built packages.