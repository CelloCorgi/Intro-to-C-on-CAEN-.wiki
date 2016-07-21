# Arithmetic Operators

In C++ there are several built in arithmetic operations that you can do on variables:

* `+`: The addition operator:
```c++
int numDaysInWeek = numWeekDays + numWeekendDays;
cout << 5 + 4.0 + numDaysInYear;
int i = 10;
i++; //Equivalent to i = i + 1 and i += 1
```
* `-`: The subtraction operator:
```c++
int numWeekDays = numDaysInWeek - 2;
cout << 5 - 4.0 + numDaysInYear;
int i = 10;
i--; //Equivalent to i = i - 1 and i -= 1
``` 
* `*`: The multiplication operator:
```c++
int daysInYear = 52 * 7;
cout << 5 * 4.0 + numDaysInYear;
int i = 10;
i *= 5; //Equivalent to i = i * 5
``` 
* `/`: The division operator:
```c++
int fullWeeksInYear = 365 / 52;
cout << 5 / 4.0 + numDaysInYear;
int i = 10;
i /= 5; //Equivalent to i = i / 5, in this case the answer is 2
```
* `%`: The modulo operator: (a mod b == a % b == remainder when a / b)
```c++
int remainingCandy = numKids % numCandyPerKid;
int i = 10;
i %= 5; //Equivalent to i = i % 5, which in this case is 0
```

### The woes of Integer Division:

Variables of type **int** can not store fractions. In fact, only variables of type **double** or **float** can store decimals. If you divide two integers, the result will be truncated to an integer even if you ultimately store the value in a double.

For example:
```c++
double num = 11 / 2;
cout << num; //will print 5.
```

This can be fixed by either adding a decimal point to one or both of the numbers, or casting one or both to a double:
```c++
double num = 11.0 / 2;
cout << num; //will print 5.5.
num = 11 / 2.0;
cout << num; //will print 5.5.
num = double(11) / 2;
cout << num; //will print 5.5.
```
This can be a hard to find bug, so be careful!

### Mini Code Challenges: 

Here is an example program that converts US Dollars to Euros:

```c++
#include <iostream>
using namespace std;

int main() {
    //Gets the USD from the user
    cout << "Enter the number of dollars you want to convert: ";
    double usd = 0.0;
    cin >> usd;

    //Finds the number of euros and prints the result
    double euros = usd * 0.907;
    cout << usd << " USD is equivalent to " << euros << " Euros!" << endl;
    return 0;
}
```

1. Make a file and compile and run the above program. Can you modify to program to convert Euros to Dollars
2. How about making a program that converts temperatures Celsius to Fahrenheit? 
3. Now try creating a program that takes in your height in feet and inches and then prints out your height in centimeters!

# Logical Operators

C++ also has a set of built in logical operators. These operators are used when seeing if things are true or false, and they are often used in **if/else** and **loop** conditions. That is, you might use an expression with logical operators to see if you should continue looping or if you should break out of the loop. Here are some of the built in logical operators:

1. `!`: The Not operator: This operator evaluates to the negation:
```c++
true //Evaluates to true
!true //Evaluates to false
false //Evaluates to false
!false //Evaluates to true
```
2. `==`: The Equality operator: This operator evaluates to true if both sides of the operator are the same, false otherwise:
```c++
1 == true //Evaluates to true 
//Note: true and false are reserved words in C++, true == 1, and false == 0)
true == 0 //Evaluates to false
false == false //Evaluates to true
"Hello" == "Hello" //Evaluates to true
1 == 2 //Evaluates to false
```
3. `!=`: The Not Equality operator: This operator evaluates to true if both sides of the operator are different, false if they are the same:
```c++
1 != true //Evaluates to false 
true != 0 //Evaluates to true
false != false //Evaluates to false
"Hello" != "Hello" //Evaluates to false
1 != 2 //Evaluates to true
```
4. `&&`: The Logical And operator: This operator evaluates to true if the expressions on either side **both** evaluate to true:
```c++
true && true //Evaluates to true 
true && false //Evaluates to false
false && true //Evaluates to false
false && false //Evaluates to false
(1 < 2) && (2 < 1) //Evaluates to false
(!false) && (20 >=20) //Evaluates to true
```
5. `||`: The Logical Or operator: This operator evaluates to true if at least one of the expressions on either side evaluates to true:
```c++
true || true //Evaluates to true 
true || false //Evaluates to true
false || true //Evaluates to true
false || false //Evaluates to false
(1 < 2) || (2 < 1) //Evaluates to true
(!false) || (20 >=20) //Evaluates to true
(!false) || (20 >=20) && (false || false) //Evaluates to False
```
6. `<, <=, >, >=`: The inequality operators: These work a lot like the equality operator, except with inequality.
 
### Practice Problem
[Here](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/logicalOperators.pdf) is a cheat sheet and some practice problems that I wrote for logical opperators.

For a more in-depth reference, see [http://www.cplusplus.com/doc/tutorial/operators/](http://www.cplusplus.com/doc/tutorial/operators/).