much index. Such array. very dynamic.

# Creating arrays
Arrays are stored as pointers.
The built in array creation function takes in 2 parameters. The first parameter is anything. The type from that parameter will be used as the type from the array, and the first element will be initialized to that value. The second parameter is the size, this must be an int, and is completely dynamic. All of the array except the first element will be uninitialized garbage.

## heap arrays
Heap array are made using the `array` function. To create an array of ints with a size of 20 you do: `int_ptr myIntArray = array(1,20);`.
These arrays should be deleted with the normal pointer `delete` statement.
## local arrays
Local array are created using the `local_array` function. it is completely identical to heap arrays, except it is deleted when out of scope. This is different from other langauges, since the array is still dynamic.

# accessing arrays
Just like c or c++ you use brackets to access and modify arrays.
# Objects
Arrays to not construct or destruct objects within! For this functionality, use standard library arrays.
# Pointers
Arrays can not contain Pointers. Use a wrapper class that contains the pointer instead.