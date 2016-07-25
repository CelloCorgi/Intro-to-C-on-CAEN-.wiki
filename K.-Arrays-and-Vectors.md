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

Note: The size of an array **must** be known at compile time. That means the size must either be a literal number or a constant variable such as `const int ARRAY_SIZE = 50`.

See [this](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/arrays.pdf) slide deck for more information about arrays

#### 2D-Arrays

If you think about the 1D-arrays you've seen so far like a row of boxes that need to be filled, you can think of a 2D-array like a grid. 2D-arrays (and higher dimensional arrays!) are incredibly useful for more complicated data structures. One example where a 2D-array would be useful is in modeling the board in a board game like chess or checkers. Here is some example code using a 2D array:

```c++
#include <iostream>
using namespace std;

int main() {
    const int BOARD_SIZE = 8;
    //Declare the board
    bool gameBoard[BOARD_SIZE][BOARD_SIZE];

    //initialize the board so that the board is empty
    for (int row = 0; row < BOARD_SIZE; ++row) {
        for (int col = 0; col < BOARD_SIZE; ++col) {
            gameBoard[row][col] = false;
        }
    }

    //Place a piece in the upper left corner
    gameBoard[0][0] = true;

    //Place a piece in the lower right corner
    gameBoard[BOARD_SIZE - 1][BOARD_SIZE - 1] = true;

}

```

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

2D-vectors can be done and are basically a vector of vectors.

For more information about vectors and exampels of how to use them, see the [standard library page](http://www.cplusplus.com/reference/vector/vector/).

## Array and Vector Practice Problems

1. Write a program that takes in the age of 10 people, store the ages in an array, then print out the average age. You can also try and find the median age. This will involve sorting the ages, which may be challenging. We'll talk about sorting algorithms tomorrow. 
2. A slight modification of the last problem: Write a program that takes in ages until the user enters -1, store these ages in a data structure, and then print out the average (and median!). Should you use an array or a vector in this case?
3. Now you have the background to start thinking about [Project Euler Problem 18](https://projecteuler.net/problem=18). This, and the associated [Problem 67](https://projecteuler.net/problem=67) were two of my favorite Project Eulers when I was learning how to code. You can store the triangle in an array or vector (either 1D and use some math for indexing, or a 2D array). Note, figuring out the trick for Problem 67 might be quite challenging.
4. Make an AI to solve Sudoku! For this one, you will write an AI to try and solve a Sudoku board. There are many ways to try and do this. I've uploaded some suggested starter code for you to use, but if you have your own ideas, go ahead and try them out! [Here](http://www.instructables.com/id/Sudoku%3Asolving-it-for-beginners-and-the-expirience/) is a link to a tutorial for sudoku if you are unfamilliar with the game.