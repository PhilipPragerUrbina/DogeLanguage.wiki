
![multiple-doge-shiba-inu-faces-meme-znvflikhhbzqhz0r](https://user-images.githubusercontent.com/72355251/179321928-be2628e2-72c0-4dbb-bcbe-bdb8a5c6de3d.jpg)



# Includes
Include a doge file like this:
`#include "foobar.doge";`
or `#include "m_folder/foobar.doge";`
It is relative to the project(console) directory.
Includes can be put anywhere in a file, but it is not recommended to put inside of functions. 

# Imports
Import a library like this:
`#import FooBar;`

This will try to find a file named FooBar.dogel and include it.
## Creating a library
The dogel file for a library can be in the immediate project directory. Any other files(Includes or Links) that the dogel file uses can be in other folders which then can be relatively referenced to the project directory.

## Creating a global library
To create a library that can be imported from anywhere(like the standard libraries), create a folder with the library name in the `libraries` directory by the doge compiler executable. In the folder you can then put the dogel file with the same name, along with any additional links or includes.

# Link
Link and external file like this:
`#link "foobar.o";` or `#link "foobar.cpp";` or `#link "my_dir/foobar.cpp";`

Link supports cpp files which are then compiled by clang, gcc, or msvc. It also supports object files, which can be pre-compiled cpp files or potentially other languages.
## Binding
Example using a c++ function in doge:

c++: `extern "C"  int toInt_float(float a) {
    return (int)a;
}`

doge: `extern int toInt(float a);`

Notice how the doge argument type names are specified in the c++ file.

To call a doge function from c++ just use a normal c++ extern and a normal doge function.


