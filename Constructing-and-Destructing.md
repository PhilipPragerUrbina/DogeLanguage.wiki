
## Constructing

Such create

Create a function of the same name as the class within the class. Should be of void type. Can take any parameters, completely overloadable. This will be called when a new object is created using `foo = new my_class_name(params)` or `foo = my_class-name(params)'. if it has no parameters, it will also be called when the variable is created uninitialized `my_class foo;`.
### Default Constructor
Before the specified constructor is called, the default constructor is called. The default constructor simply initializes and constructs any member variables

## Destructing

Much garbage.

Create a void function named `destruct` with no parameters in your class. Will be called on delete(pointers) and when out of scope(local vars).
### Default Destructor
Before the specified destructor is called, the default one is called. It simply destructs all the member variables, calling their destructors.
### Garbage
Destructors are always called for variables, whether they had initialized members or not. Be aware that leaving a member uninitialized may result in it's destructor not working if that member is referenced. Make sure to initialize all your members or set them in the constructor if you use them in the destructor.