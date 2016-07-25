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

