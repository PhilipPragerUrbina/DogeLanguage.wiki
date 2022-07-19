Such reuse.

# Creating a template
To create a template you need to make a class, but before the name, you also specify the `template` keyword.

`class template my_template{`

Then, inside of the class, you can use `type` where you want the templated type to be. this can be used for members, parameters, returns, pointers. You can also access members of that type if you know types that will be passed in will have that member. Currently only one template type at a time is supported.

`type foo;
foo.member_I_know_it_will_have();`

For things like constructors, you can just use the template name, it will be replaced automatically.

You can not use a template function without a use statement.

# Using Templates
To use a template you make a use statement. A use statement declares the template function with the templated type under a new name. A bit like Zig.

`use template_name as new_name using type_name;`;

For example: `use linkedList as linkedListForInts int;` Then you can use the `linkedListForInts`. 

The template use statement acts like a class declaration, so put it outside of functions or other classes. 