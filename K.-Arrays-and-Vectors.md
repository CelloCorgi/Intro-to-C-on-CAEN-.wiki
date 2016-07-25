## Arrays

So far, our variables have really only held one thing each: an `int` variable can only hold one integer value and so on. But sometimes, it is important to group related data in one structure. For example, let's say you're an elementary school teacher and you needed to write a program that stored every student's current grade percentage. So far, you could do that by having a variable for each student, but if you had 50 students, that's 50 variable names. Even worse, if you wanted to print all of the grades you would have to have 50 **cout** statements, something like:

``c++
cout << grade1 << endl;
cout << grade2 << endl;
cout << grade3 << endl;
.........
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