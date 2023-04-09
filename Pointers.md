So reference. Much point. Such delete.

![57m1lc](https://user-images.githubusercontent.com/72355251/179321849-3090a94d-d20b-4916-8e3c-404a008698a2.png)


## Referencing
Putting `&` in front of an existing variable that **is not** a pointer will create a reference to that variable.
This basically returns a pointer to that variable.

Example: `shibe_ptr reference_to_shibe = &doge;`

pointers to pointers are not supported because the stuff like this happens `shibe_ptr_ptr_ptr_ptr_ptr shibe_chain = &&&&&&&&a;`

## Pointer types
Any class or primitive type followed by `_ptr` is the pointer version of that type. `type_ptr` in doge is the equivalent to `type*` in c++. This means that the multiplication operator is not being used in multiple places!

Example: `int_ptr int_reference = &int_variable;`

## Dereferencing
When you put `&` in front of a variable(just like referencing) but it **is** a pointer. This will dereference the pointer rather than reference it(this works since pointers to pointers are not supported).
### creating a copy
`shibe doge_copy = &doge_pointer;`
### assigning a value to pointer's value
`&doge_pointer = new_doge`

`&counter_pointer = &counter_pointer + 1`

### accessing a member variable
`&doge_pointer.food = 300;`

`&doge_pointer.bark();`

## Creating a variable on heap
Doge creates variables on the heap by copying an existing stack variable or object.
Example creating a dynamic float:` float stack_float = 14;`

`float_ptr heap_float = new stack-float;`
Heap float also has the value of the stack float.

Example creating an object:
`shibe_ptr heap_doge = new shibe("woof");`

`shibe("woof")` creates a new shibe object, which is then copied to the heap by the `new`.

## freeing memory
Just call delete on a pointer.
`delete doge_ptr`

## limitations
Doge breaks the pointer to pointer exception when dealing with chars, this will be fixed once arrays are added. Doge still needs more warnings and error checks to be added to the pointers.

