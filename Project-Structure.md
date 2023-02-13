# Technologies Used in Project

* C++ is the primary choice of language for this project. This is because compiled C++ programs are very fast, which is valuable for ground station software as the system's computer prioritizes energy efficiency over compute power.
* The first choice for the interface library is Qt. Qt is a tried-and-true interface library that is very popular, and has very good support for C++. Additionally through the use of Qt Designer, it has a great workflow for designing UIs quickly.

# Project Structure
The project structure should take the following form:
```
/ui/
/src/
  /map/
    ...
  ...
main.cpp
Makefile
```
- The `/ui` directory is for all classes related to the user interface. This also includes the `.ui` file that defines the interface and the class generated from it.
- The `/src` directory is for all classes under the hood that are not related to the user interface. They might be further subdivided into more directories inside the src folder.
- `main.cpp` contains the `int main()` function that runs the program. The `main()` method for this application essentially just instantiates a class that represents the entire application.
- A `Makefile` should be included for compilation and cleanup purposes.