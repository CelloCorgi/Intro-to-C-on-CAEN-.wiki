When learning a new programing language, the first thing to do is write a Hello world program. This is a program that prints the string "Hello World!". In this part of the tutorial, you will learn how to write, compile, and run your first program. You will also learn basic input and output in C++.


# The tools you will use:

### CAEN Linux Machines

Text Editor to Write Code: **Gedit**

Command Prompt for Compiling and running code: **Terminal**
* You can find both by clicking the bar in the lower left corner of the screen and searching for it by name

### Mac

Text Editor to Write Code: **[Sublime](https://www.sublimetext.com/)**
* This is my personal favorite - it's also free to download and use

Command Prompt for Compiling and running code: **Terminal**

### Windows

Unfortunately, running and compiling C++ on Windows via command prompt isn't simple. It can be done, but it takes some finagling. For now, use the Linux machine. If you are interested, we can get it set up on your personal machine and / or help install, Visual Studio, an IDE that will be talked about later in this camp.


# Getting Set Up:

In general, C++ code is written in files with names that have no spaces and end with **.cpp**. Your first program will be written in a file named **helloworld.cpp**. You can create this file by opening up the text editor you are using and selecting **File->Newfile**. Save the file to your **Desktop** and name the file **helloworld.cpp**. 

Now that you have made a **.cpp** file, you have to navigate the Terminal so that it is in the same place that you saved your file. By that, I mean that in its most basic, Terminal provides a way to traverse through your computers file system, kind of like **Finder** on mac. Here's how to navigate to your **Desktop** in Terminal where you saved **helloworld.cpp**.

1. Type `pwd`. This stands for **present working directory**, and shows where you currently are in your file system after you press return.
2. Type `ls`. This stands for **list** and will list all of the folders and files in your present working directory. 
* If you do not see **Documents** as one of the folders, type `cd ~`. This changes the directory to the home directory. If you type `ls` again, you should now see **Documents**.
3. Type `cd Documents/`. This stands for **change directory**. If you now type `pwd`, it will show you are in **Documents**. If you type `ls`, **helloworld.cpp** should appear.

You're now all set up to start coding!

# The Code:

It's time to write your first program. All code will be written in the file helloworld.cpp.

Here is what a Hello World program in C++ looks like:

```c++
#include <iostream>
using namespace std;

//This program prints Hello World! to the console

int main() {
    cout << "Hello World!" << endl;
    return 0;
}

```

Okay, now let's break that down line by line: 

1. `#include <iostream>`: This line says that the pre-written code in the **iostream** library can be used in this program (this is a lot like when you included **CapacitiveSensor.h** in the arduino tutorial). **iostream** stands for input/output stream. Here, it is necessary to include this because we will be using an outstream to print "Hello World!".
2. `using namespace std;`: This line says that this program uses the standard namespace. This is, in general terms, a collection of predefined variables. **cout** and **endl** are two variables found in the standard namespace. Note the semicolon at the end. This marks the end of a statement in C++. 
3. `//This program prints Hello World! to the console`: This line is a comment; it doesn't change how the code runs, but they can be helpful for remembering and finding specific parts of your code.
4. `int main() {`: This is the first line of the main function. Every C++ program must have exactly one main function. This is where the code starts to execute. In C++, the main function returns an integer (**int**) value to tell the computer if the program ran successfully. When main returns 0, it means that all went well. Everything between the {'s is part of main.
5. `cout << "Hello World!" << endl;`: This line actually prints to the console. **cout** is an outstream variable. Outstreams are defined in **iostream**. **cout** is a specific **instance** of an outsteam that prints to the console (rather than to something else, such as a file). **cout** is defined in the standard namespace. **endl** stands for endline and prints a newline to the console.
6. `return 0;`: This says that main ran successfully. This line is optional. 
7. `}`: This marks the end of the main function

# Compiling and Running:

At this point, you have completed the code in **helloworld.cpp**. Now you have to compile and run that code! Compiling takes the code you have written and creates an executable (this is basically a translation of your code into machine readable code). Once you have generated an executable, you need to run that executable to run the program. Both steps will be done by typing into the terminal. Make sure you save your code before compiling!

Compiling **helloworld.cpp**: `g++ helloworld.cpp -o helloworld`

Running **helloworld**: `./helloworld`


For this to work, your terminal must be in the same file location as the file you are trying to compile and run. Navigating to the correct spot can be done with the bash commands that were introduced earlier.

Here are the general formats for compiling and running C++ code:

Compiling: `g++ fileNameToCompile.cpp -o executableName`

Running: `./executableName`

# Basic Input and Output:

Output to console: `cout << variable1 << " " << variable 2;`

Input from console: `cin >> variable1;`

* This saves information typed by the user into to program

For a more in-depth introduction into **cin** and **cout**, see [http://www.cplusplus.com/doc/tutorial/basic_io/](http://www.cplusplus.com/doc/tutorial/basic_io/).

# A simple modification of Hello World:

Let's use the information we just learned, to modify our helloworld program so that it asks the user for their name, and then tells them Hello:

```c++
#include <iostream>
using namespace std;

//This program prompts the user to enter their first name
//    It then says hello to the user

int main() {
    cout << "What is your first name?" << endl;
    string firstName = "";
    cin >> firstName;
    cout << "Hello " << firstName << "!" << endl;
    return 0;
}

```

Try running and compiling this code yourself. Feel free to make changes and see what happens!