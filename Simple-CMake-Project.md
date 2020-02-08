this is the documentation page for the simple cmake project.

# Unit Testing with Google Test
## Prerequisites
* need debian platform (e.g. Ubuntu 18.04)
* install google tests `sudo apt-get install libgtest-dev`

## How to incorporate

Say you have a class called `simple_library`. You want to test it. Here's how you structure a test .cpp file:
```cpp
#include <simple_library>
#include<gtest/gtest.h>











