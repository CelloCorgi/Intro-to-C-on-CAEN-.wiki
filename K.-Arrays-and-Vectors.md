## Arrays

So far, our variables have really only held one thing each: an `int` variable can only hold one integer value and so on. But sometimes, it is important to group related data in one structure. For example, let's say you're an elementary school teacher and you needed to write a program that stored every student's current grade percentage. So far, you could do that by having a variable for each student, but if you had 50 students, that's 50 variable names. Even worse, if you wanted to print all of the grades you would have to have 50 **cout** statements, something like:

```c++
cout << grade1 << endl;
cout << grade2 << endl;
cout << grade3 << endl;
//.........
```

This is where arrays come in. An array is a **data structure** that groups like data together. For example, in the above situation, you could store all 50 grades in a single array `int studentGrades[50];`. Then, if you wanted to print out all the grades, all you would need is a single for loop, something like:

```c++
for (int i = 0; i < 50; ++i) {
    cout << studentGrades[i] << endl;
}
```

Notice, arrays are 0 indexed: That is, the first element can be accessed at arr[0].

See [this](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/arrays.pdf) slide deck for more information about arrays

## Vectors

If you've ever programmed before, one thing you may have noticed is strange about arrays in C++ is that they don't know their own size. That is, the size of an array must be determined at compile time and a separate variable must be included to store the size of the array. If you want the actual array to be able to grow and shrink (not just the size variable), or you don't know how big the array needs to be when you compile the program, than the array might not be the right data structure to use.

In this case, you might want to consider using `std::vector`. A vector is a lot like an array; once they are made, each element can be accessed in a similar manner. The difference is that vectors know their own size and come with a lot of prewritten functions that can be incredibly useful.

Here's a short example program:

```c++
#include <iostream>
#include <vector>

using namespace std;

int main() {
    vector<int> numVec; //Makes an empty vector of ints
    for (int i = 0; i < 10; ++i) {
        numVec.push_back(i); //Adds the numbers 0 through 9 to the vector
    }
    cout << numVec.size(); //Will print 10 
}
```

For more information about vectors and exampels of how to use them, see the [standard library page](http://www.cplusplus.com/reference/vector/vector/).