
![hero-image fill size_1248x702 v1611609899](https://user-images.githubusercontent.com/72355251/179321478-4c1dc02f-b8ba-45e0-bef7-f12d29221024.png)


Doge requires a c++ compiler to assemble, bind, and link it's object files. You can do this manually using the filenames outputted by the doge linking process if you want to use your own compiler. This process only happens if you output to exe. 

Doge will automatically try and use clang, gcc, or msvc. It will try them in that order, you can not select which one it uses, it will use one that works.

You most likely do not need to have administrator privileges enabled.  
### Clang
Clang should work right out of the box with no problems. Uses clang++.
### GCC
GCC may work on some platforms, but not always, since it does not always recognize the .o files. Uses g++.
### MSVC
MSVC will work great as long as you specify the location of the vcvarsall.bat so that doge can use the same env variables as the visual studio development console(It also spits out the command if you want to run it in your VS dev command prompt yourself instead). The location can be set using the -m or --vcvarsall option when running doge. Make sure to set the directory of the file, not the file itself. The directory will probably need quotation marks around it if it has spaces.  Setting this does not mean doge will use msvc if other compilers are available. The msvc bat file can be from the 64 bit or 32 bit version.

Example: `doge.exe -m "C:\Program Files (x86)\Microsoft Visual Studio\2019\Community\VC\Auxiliary\Build"`