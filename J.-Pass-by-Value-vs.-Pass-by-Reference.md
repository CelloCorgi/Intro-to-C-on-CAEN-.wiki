When talking about functions, we also briefly talked about scope.

Recall; **scope** is the concept that variables are only available in the `{ }` that they are defined inside. With functions, this means that any variables defined inside of the function can only be used inside of the function. These local variables are actually rendered unreachable when the function ends. This is all well and good, but how do you determine the scope of function parameters? That is, how are the values that you pass into a function affected by scope?

Well, it turns out that function parameters are really just local variables that are given an initial value when the function starts. That means that in normal circumstances, the original variable whose value is passed into a function remains unchanged while the function executes. This is called **pass by value**. Here's an example:


```c++
//PASS BY VALUE EXAMPLE
void square(int x) {
   // this x is a local variable, so it is gone when the function is done
    x = x * x;
}

int main() {
    int x = 5;
    //because x is passed by value and no return value is saved, 
    //    any call to square() cannot modify this x
    square(x);
    // This will print 5, not 25
    cout << x << endl;
}
```

But what if you actually wanted the changes to the function's variable to be reflected in the original? Then, you might consider passing the variable by reference!

A reference is basically a second name for a variable that lives in a certain place in memory (in some ways, they are similar to pointers, which you will learn about later). Basically, when you pass by reference, the parameter that you pass is just another name for an existing variable rather than a full copy of a variable. This means that any changes to the reference change the original variable. A reference variable is indicated by `&`. Here's an example:

```c++
//PASS BY REFERENCE EXAMPLE
void square(int & x) {
   // this x is a reference to the variable passed to the function
   //    In this program, x references where z is in memory
    x = x * x;
}

int main() {
    int z = 5;
    //because z is passed by reference
    //    any changes to x in square() could modify z
    square(z);
    // This will print 25, not25
    cout << z << endl;
}
```

For more information, see [this](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/val_vs_ref.pdf) slide deck.

One final note: Arrays (which you'll see next section) are always pass by reference. This will be explained farther when we learn about pointers, but till then, know that arrays are the only thing in C++ for which this is the case. 
