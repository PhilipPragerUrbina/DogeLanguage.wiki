## Includes
Include a doge file like this:
`#include "foobar.doge";`

Includes can be put anywhere in a file, but it is not recommended to put inside of functions. 

## Imports
Import a library like this:
`#import FooBar;`

This will search the project directory and the doge `libraries` directory for a file named FooBar.dogel and include it.

## Link
Link and external file like this:
`#link "foobar.o";` or `#link "foobar.cpp";`

Link supports cpp files which are then compiled by clang, gcc, or msvc. It also supports object files, which can be pre-compiled cpp files or potentially other languages.
## Binding
Example using a c++ function in doge:

c++: `extern "C" DLLEXPORT int toInt_float(float a) {
    return (int)a;
}`

doge: `extern int toInt(float a);`

Notice how the doge argument type names are specified in the c++ file.

To call a doge function from c++ just use a normal c++ extern and a normal doge function.


