In C++, a variable is a name for some piece of data that you use in the program and store in memory. C++ is strongly typed. That means that every variable must have a type associated with it that says what type of data you are storing. Once the type for a variable is defined, it can not be changed as long as that variable is usable. Here are the basic types in C++:

* `bool`: This stands for **Boolean**. It's a variable that can either be true or false. false is represented in memory by storing 0. True is represented by anything other than 0. Ex: `bool isHotOutside = true;`: This defines a bool named isHotOutside and initializes it to true.
* `char`: This stands for **character**. Ex: `char middleInitial = 'L';`
* `int`: This stands for **integer**. Ex: `int numCarsMade = 4000;`
* `float`: This stands for floating point. Ex: `float costOfMilk = 2.99;`
* `double`: very similar to a float, except can hold larger decimal numbers. Typically preferred over float. Ex: `double parkArea = 100.563;`


You may also see type `string`. This is a variable that can hold many characters at once. Therefore, it is not technically a basic data type. Ex: `string hello = "Hello World!";`

For more information about basic data types, [this tutorial](http://www.tutorialspoint.com/cplusplus/cpp_data_types.htm) is a good reference.

More complex types can be created as needed. This will be talked about later on in the camp.