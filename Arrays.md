 much index. Such array. very dynamic.

![210607-doge-meme-2x1-se-431p_8e4569eb64c3005de8936d44b30620cc](https://user-images.githubusercontent.com/72355251/179320904-8b1c2e90-9181-414c-86bf-19ed76176382.jpg)


# Creating arrays
Arrays are stored as pointers.
The built in array creation expression takes in 2 parameters. The first parameter is the type.  The second parameter is the size, this must be an int, and is completely dynamic(does not have to be constant). All of the array will be uninitialized garbage.


## heap arrays
Heap array are made using the `array` expression. To create an array of ints with a size of 20 you do: `int_ptr myIntArray = array int 20;`.
These arrays should be deleted with the `destroy` statement.
### Destroy statement
The destroy statement is identical to the delete statement, except that it does not call destructors. this should be used for arrays, unless you want the destructor to be call on only the first element, which may contain GARBAGE.
## local arrays
Local array are created using the `local_array` function. it is completely identical to heap arrays, except it is deleted when out of scope. This is different from other languages, since the array is still dynamic.

# accessing arrays
Just like c or c++ you use brackets to access and modify arrays.
# Objects
Arrays to not construct or destruct objects within! It is recommended not to use classes that require destructors or copy constructors. if you must, you should create a separate one and call it yourself. Examples: `arr[2] = my_object.copy()` or `arr[2].arrayDestruct(); destroy arr;`
# Pointers
Arrays can not contain Pointers. Use a wrapper class that contains the pointer instead.

# SL Array
Use this wrapper to store things like length.