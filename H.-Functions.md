## Introduction to Functions

A function in C++ is a subset of code that can be called again and again. You can think about functions in computer science as being similar to mathematical functions: they both have inputs and output, and every time the function is called, the same set of determinations are made.

Functions are used by programmers when writing code for several reasons. Some of these reasons include:
* Functions make code easier to read
* Functions improve code maintainability
* Functions increase code versatility 

It should be noted that programmers both regularly use existing functions and write their own when necessary.

Now, look through [this](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/functions.pdf) set of slides to get an introduction to functions in C++ and try some practice problems!


## Example function:

Here is code for a function that converts US Dollars to Euros:

```c++
// This function takes in a number of US Dollars and returns the equivalent Euros

double USD_to_Euros(double numUSD) {
    double conversionRate = 0.911377638;
    double numEuros = numUSD * conversionRate;
    return numEuros;
}

```

Here is some code in main that calls the above function:

```c++
int main() {
    
    // Get the function inputs
    double usersUSD = 0;
    cout << "Enter the number of USD you would like to convert to Euros:\n";
    cin >> usersUSD;

    // Here we call the function we wrote above
    // We save the result of the function in a variable
    double equivalentEuros = USD_to_Euros(usersUSD);

    cout << "You need " << equivalentEuros << " Euros\n";
}
```

Note: Functions can take zero parameters and/or have a return type of `void`. Functions with a return type of void do not return anything. An example would be a function that prints an ascii smiley-face to the console.

Now, in an earlier section you were asked to write a program that converted temperatures in fahrenheit to celsius. Can you modify this program so that the calculation is in a function? What about the program that returned your height in centimeters - can you modify this program to include a function as well?




