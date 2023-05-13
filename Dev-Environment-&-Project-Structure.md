# Technologies Used in Project

* C++ is the primary choice of language for this project. This is because compiled C++ programs are very fast, which is valuable for ground station software as the system's computer prioritizes energy efficiency over compute power.
* The first choice for the interface library is Qt. Qt is a tried-and-true interface library that is very popular, and has very good support for C++. Additionally through the use of Qt Designer, it has a great workflow for designing UIs quickly.

# Development Environment for Project
- Given that the target system for this project is Linux, the software should be tested on Linux. Specifically with some of the COM port interactions, having a proper Linux system to test will be important because different operating systems handle COM ports differently. For those of you working on this project, I recommend the following options:
1. Use a native Linux system, if possible. We always have access to the Odyssey board for testing purposes if we need it.
2. Use a virtual machine (as long as it has USB passthrough).
3. If on Windows, use Windows Subsystem for Linux (especially if on W11 since it has GUI support. W10 can make GUIs work but you need to do some extra work setting up an Xserver for GUI stuff)

## Linux Setup
- A distro such as Ubuntu 20.04 or newer is recommended
- Use g++ for the compiler (`sudo apt-get install g++`)
- Needs make to run project (`sudo apt-get install make`)
- Also needs Qt and its dependencies:
  - `sudo apt-get install build-essentials`
  - `sudo apt-get install qtcreator`

## MacOS Setup
- Make sure that when following the instructions in the guide below, you are installing **QT 5**, NOT QT 6. Qt 6 is not fully backwards-compatible with all the features present in Qt 5, so there is no guarantee the project will work if you use Qt 6.
- [See this guide for installing Qt and the necessary tools on Mac OS](https://web.stanford.edu/dept/cs_edu/resources/qt/install-mac)
  - Note that you will skip Steps 6 and 7 since they are not relevant to the development of StarrTracker.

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