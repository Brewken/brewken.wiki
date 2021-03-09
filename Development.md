# Development: Getting Started
These notes are written on the assumption that you're developing on Linux.  Developing on Windows or Mac should be pretty similar, but a few of the details might differ slightly.

## Prerequisites
To build brewken, you will first need to install [cmake](http://www.cmake.org), git, Xerces-C++, Xalan-C++, Doxygen and the Qt development libraries.  On Debian systems like Ubuntu, this is a question of installing the following packages (with sudo apt install or similar):

* cmake (>= 2.8.11)
* git
* libxerces-c-dev
* libxerces-c-doc
* libxalan-c-dev
* libxalan-c-doc
* doxygen
* qt5-default
* qtbase5-dev
* qttools5-dev
* qttools5-dev-tools
* qtmultimedia5-dev
* libqt5webkit5-dev
* libqt5sql5-sqlite
* libqt5sql5-psql
* libqt5svg5
* libqt5svg5-dev
* libqt5multimedia5-plugins

You will also need a compiler for which cmake can generate project files or makefiles, such as g++ or clang++.

## GitHub and Git
Git automatically adds your name and email address to commits.  You can check it's using the right version of your name and the right email address via:

    $ git config --global user.email
    $ git config --global user.name

The first thing to do is create a fork of the brewken project, so you've got your own dev area on GitHub.  Once you've done this then you'll have a page https://github.com/yourusername/brewken (but with yourusername replaced by your username).

Now get things set up on your local machine:

    $ git clone https://github.com/yourusername/brewke`
    $ cd brewken
    $ ./setupgit.sh
    $ cd .git
    $ cat << EOF >> config
    > [alias]
    >    lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
    > EOF
    $ cd ..
    $ git remote add upstream http://github.com/Brewken/brewken.git
    $ git fetch upstream
