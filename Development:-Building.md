## Basics of compiling and running the code
    $ cd build
    $ make
    ...
    $ sudo make install

Build is largely controlled by two files:
* [brewken/CMakeLists.txt](https://github.com/Brewken/brewken/blob/develop/CMakeLists.txt)
* [brewken/src/CMakeLists.txt](https://github.com/Brewken/brewken/blob/develop/src/CMakeLists.txt)

You can find out what other things you can build by running
    `$ make help`

## Automated Tests
There are a few automated tests you can run with
    `$ make test`
See [Automated Tests](https://github.com/Brewken/brewken/wiki/Automated-Tests) for more details.

## Doxygen
You can build the source code documentation using [Doxygen](https://www.doxygen.nl/index.html) with the following command:
    $ make source_doc
    ...
You can then open `brewken/build/doc/html/index.html` in a web browser.
The settings for Doxygen are in [brewken/doc/Doxyfile.in](https://github.com/Brewken/brewken/blob/develop/doc/Doxyfile.in)
