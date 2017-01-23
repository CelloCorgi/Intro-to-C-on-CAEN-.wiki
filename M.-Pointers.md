##Introduction

All variables in C++, no matter their type, are stored at some address in memory. For example, you could have a variable of type integer and of value 4 located at address 1000. You could also have a variable of type double and of value 5.5 located at address 2000.

//Put a figure in here

Instead of holding an integer or a double, a variable of type pointer stores a memory address.  For example, you could have a variable of type integer pointer that holds the address 1000. The pointer variable itself would be stored somewhere else in memory.


##Declaring a Pointer

In order to make a variable of type pointer, you use a star (*) in the declaration. For example:

`int *ptr_var; //Declares an uninitialized variable of type int pointer`

In this case, `ptr_var` is a variable that can contain the address of an integer. One way that helps me read pointer variables is to read them backward. Here, we could say that ptr_var is a pointer to an integer.


##Initializing a Pointer

Declaring a pointer is all well and good, but you also have to be able to initialize pointers to useful values.  Just setting a pointer to some literal value probably isn't enough. For example, let's say you declare a pointer to a double and initialize it to 1000:

c++```
double *foo = 1000;
```

You have successfully made foo hold the address 1000. In fact, if you print out foo, you'll output 1000. However, there is no guarantee that the data stored at address 1000 should actually be treated as a double! For example, what if a programmer had previously declared a string that started at address 1000. In this case, a double pointer probably isn't what you want.

Instead, it is usually better to initialize a pointer to the address of some existing variable or object.  For example:

c++```
double *foo = 1000;
```


