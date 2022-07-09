
## Constructing

Such create

Create a function of the same name as the class within the class. Should be of void type. Can take any parameters, completely overloadable. This will be called when a new object is created using `foo = new my_class_name()` or `foo = my_class-name()`. 
### Default Constructor
Before the specified constructor is called, the default constructor is called. The default constructor simply initializes any member variables with initializers. 
### Garbage
_Creating an uninitialized variable of a class will not call the constructor nor default constructor._
 This means that it will just allocate the space for the object. You will still be able to use the object normally, but none of it's members will be initialized. **Make sure to initialize any objects or member objects if you do not want them to contain garbage at first.** The compiler will warn you of this.

Uninitialized(Not properly created): `my_class foo;`

Initialized(properly created): `my_class foo = my_class();` or `my_class_ptr foo = new my_class();` or `my_class foo = my_class(my_param);`

## Destructing

Much garbage.

Create a void function named `destruct` with no parameters in your class. Will be called on delete(pointers) and when out of scope(local vars).
### Default Destructor
Before the specified destructor is called, the default one is called. It simply destructs all the member variables, calling their destructors.
### Garbage
Destructors are always called for variables and members, whether they were initialized or not. Be aware that leaving an object uninitialized may result in it's destructor not working, since all the member variables of that object will be garbage until initialized. If you do decide to leave an object uninitialized(ignoring the warning) make sure to set all member variables that the destructor uses before it is called.