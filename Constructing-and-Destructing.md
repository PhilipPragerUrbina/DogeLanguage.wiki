
![360_F_81361726_fZqTu1kXR5ycf0kCRP8aFzOo3gTZbiN6](https://user-images.githubusercontent.com/72355251/179321572-47509935-3b68-46c7-af99-746ddf7ad864.jpg)


## Constructing

Such create

Create a function of the same name as the class within the class. Should be of void type. Can take any parameters, completely overloadable. This will be called when a new object is created using `foo = new my_class_name(params)` or `foo = my_class-name(params)`. if it has no parameters, it will also be called when the variable is created without an initializer. `my_class foo;`.
### Default Constructor
Before the specified constructor is called, the default constructor is called. The default constructor simply initializes and constructs any member variables
### Leaving Uninitialized
`my_class foo;`

As I mentioned earlier, this will call the default constructor, and a specified constructor with no arguments if it exists. If there is an initializer, the constructors will NOT be called twice. This also works the same for member variables, they will be constructed automatically by the default constructor, so unlike normal types, you do not need to initialize them.
 
## Destructing

Much garbage.

Create a void function named `destruct` with no parameters in your class. Will be called on delete(pointers) and when out of scope(local vars).
### Default Destructor
Before the specified destructor is called, the default one is called. It simply destructs all the member variables, calling their destructors.
### Garbage
Destructors are always called for variables, whether they had initialized members or not. Be aware that leaving a member uninitialized may result in it's destructor not working if that member is referenced. Make sure to initialize all your members(that are not classes) or set them in the constructor if you use them in the destructor.