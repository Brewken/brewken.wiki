## Basics of compiling and running the code
    $ cd build
    $ make
    ...
    $ sudo make install

Build is largely controlled by two files:
* [brewken/CMakeLists.txt](https://github.com/Brewken/brewken/blob/develop/CMakeLists.txt)
* [brewken/src/CMakeLists.txt](https://github.com/Brewken/brewken/blob/develop/src/CMakeLists.txt)

You can find out what other things you can build by running
    $ make help
