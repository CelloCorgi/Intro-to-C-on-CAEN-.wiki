##Introduction

In C++, streams as a way to get information in and out of a program. In general, an in-stream transfers information from the world into the program while an out-stream gets information out of the program. You have already seen streams at this point!  `cin` and `cout` are variables representing the standard input and output streams respectively. The classes they are made out of can be found in the header `<iostream>` and their actual variable names are defined in `namespace std`.

In general, all of the streams can be used the same way as you use `cin` and `cout`.

##\<iostream\>

The **iostream** library contains the headers for two classes: `istream` and `ostream` (which stand for in-stream and out-stream). `cin` is a stream of type `istream` and `cout` is a stream of type `ostream`. As a result, if you are writing a function that may want to use either `cin` or some other in-stream depending on when it was called, you can do this by having a stream type `istream`. Then when you call the function, you can pass the specific stream. For example, the following function:

```c++
int get_int(istream &ins) {
    int x = 0;    
    ins >> x;
    return x;
}
```

could be called with `cin`:

```c++
int y = get_int(cin);
```

or with some other type of stream, such as a file stream (which we will see later!):

```c++
ifstream file;
...
int y = get_int(file);
```

##Stream States

A stream can stop transmitting information for several reasons. Two of the more common reasons for a stream to stop working are if the programmer tries to read the wrong type into a variable or the file a stream was reading from ends. Therefore, every stream has four member boolean variables. These four variables indicate if the stream is still transmitting information or if it currently blocked.

The four booleans included with each stream are:

1. **good**: True if and only if the stream is working well and still transmitting information
2. **bad**: 
3. **fail**:
4. **eof**:

##\<fstream\>

##\<sstream\