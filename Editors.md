# Intellij
You can set up custom file type for Intellij IDE's like Clion or Idea. [Here's](https://www.jetbrains.com/help/clion/creating-and-registering-file-types.html#create-new-file-type) how to do it. This can be used to create basic syntax highlighting and autocomplete for doge. You can also specify custom file and live templates in these IDE's which can then also be assigned to doge.

# Visual Studio
For syntax highlighting and basic autocomplete you can set .doge files to act like c or c++ files in VSCode. Make sure you dont have the full plugin installed for those languages, or you will get errors.

# Github Copilot
If you want better autocomplete for doge, your best bet is copilot. It works in many IDE's and editors. Even though it does not officially support doge, using the context it can actually complete the syntax pretty well. This does mean you need to write a bit of code before it can complete properly.

Example:

Context(Was somewhere in the file): `int_ptr my_array = array int 21;`

Prompt: `//Create a pointer to an float array size 200 named joe`

Output: `float_ptr joe = array float 200;`
