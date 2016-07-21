At this point, it's time to take a short break from the new material and talk about some cool things you can do with the code you've learned so far. The first thing I want to bring up is [Project Euler](https://projecteuler.net/). Project Euler is a fantastic website to use to learn algorithmic thinking and have fun, especially if you like math and problem solving. Personally, it was one of my first experiences using code to solve a problem. 


The first few problems of Project Euler are relatively simple, but they get very challenging very quickly. I highly recommend making a free account and trying to solve the first problem. If you are interested, below is a possible brute force solution to the first problem that only uses coding concepts covered so far:


```c++
#include <iostream>
using namespace std;

//This program adds the multiples of 3 and 5
//	under 1000

int main() {
    int sum = 0;
    for (int counter = 0; counter < 1000; counter = counter + 1) {
        if (counter % 5 == 0 || counter % 3 == 0) {
            sum = sum + counter; // sum += counter;
        }
    }
    cout << sum << endl;
}
```

[Here](https://github.com/CelloCorgi/Intro-to-C-on-CAEN-/blob/master/1_euler.cpp) is a link to a **.cpp** file with the same code. At this point you also have enough coding knowlage to give a try at problem 2. Good luck! 