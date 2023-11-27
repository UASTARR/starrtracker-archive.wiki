
# Technologies Used in Project

* C++ is the primary choice of language for this project. This is because compiled C++ programs are very fast, which is valuable for ground station software as the system's computer prioritizes energy efficiency over compute power.
* The first choice for the interface library is Qt. Qt is a tried-and-true interface library that is very popular, and has very good support for C++. Additionally through the use of Qt Designer, it has a great workflow for designing UIs quickly.

# Development Environment for Project
- Given that the target system for this project is Linux, the software should be tested on Linux. Specifically with some of the COM port interactions, having a proper Linux system to test will be important because different operating systems handle COM ports differently. For those of you working on this project, I recommend the following options:
1. Use a native Linux system, if possible. We always have access to the Odyssey board for testing purposes if we need it.
2. Use a virtual machine (as long as it has USB passthrough).
3. If on Windows, use Windows Subsystem for Linux (especially if on W11 since it has GUI support. W10 can make GUIs work but you need to do some extra work setting up an Xserver for GUI stuff)
    * For Windows 10, you can install WSL along with a desktop (ie. XFCE), remote connect into the desktop and you effectively get a good-performance virtual machine.
    * For Windows 11, WSL has a feature called WSLg, which lets it natively support graphical applications. Any graphical application opened from the command line (ie. `xcalc`) will open in its own window without any additional setup.

## Part 1: Installing Prerequisites

### Native Linux Setup
We strongly recommend using an Ubuntu-based distro of Linux for the sake of compatibility. Some options are Ubuntu (20.04 or newer preferred), Linux Mint, Lubuntu, Kubuntu, Xubuntu, Zorin OS, etc. Remember that for whatever solution you choose for this setup, make sure it has a desktop/graphical interface as you will need it. Headless Linux will not work.

1. Install your Linux distro of choice. This can be inside a virtual machine (either Virtualbox or VMWare is recommended) or on bare metal hardware.
2. To make sure your APT package library is up to date, run `sudo apt-get update && sudo apt-get upgrade`.
3. Make sure that G++ is installed. This will be the C++ compiler that we'll use to compile the project. You can check if it's installed by typing `g++ --version` in the console. If it doesn't recognize the command, install it with `sudo apt-get install g++`.
4. Make sure that Make is installed. This will be a tool we use to manage and control the build process. Again, you can check if it's installed with `make --version` and if not installed, install it with `sudo apt-get install make`.
5. Install build essentials with `sudo apt-get install build-essential`.
6. Install the Qt5 library with `sudo apt-get install qt5-default`. If this does not work, try `sudo apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools`.
7. Install Qt Creator, the IDE used for Qt projects, with `sudo apt-get install qtcreator`.
8. Install the Qt5 serial port communication tools with `sudo apt-get install libqt5serialport5-dev`
9. Install the Qt5 graphing tools with `sudo apt-get install libqt5charts5-dev`
10. Install Qt5 support for OpenStreetMaps with `sudo apt install qtlocation5-dev qtpositioning5-dev` and `sudo apt install qml-module-qtlocation qml-module-qtpositioning`.

### Windows 10 Setup (with WSL and Remote Desktop Connection)
Basically, follow along with this video: [Install Desktop GUI for WSL | WSL Enable Desktop Guide by TroubleChute](https://www.youtube.com/watch?v=QC7a9nowsz8)

### Windows 11 Setup (with WSL/WSLg)
TODO

### MacOS Setup
*NOTE: There are some known issues with the install process of Qt5 on Mac OS. We're working on workaround solutions.*
- Make sure that when following the instructions in the guide below, you are installing **QT 5**, NOT QT 6. Qt 6 is not fully backwards-compatible with all the features present in Qt 5, so there is no guarantee the project will work if you use Qt 6.
- [See this guide for installing Qt and the necessary tools on Mac OS](https://web.stanford.edu/dept/cs_edu/resources/qt/install-mac)
  - Note that you will skip Steps 6 and 7 since they are not relevant to the development of StarrTracker.

## Part 2: Setting up Qt Creator and Building the Project
This procedure should mostly be the same regardless of OS/setup since it uses command line tools common to each platform.
1. Using `git`, clone the StarrTracker repository.
2. In the command line, verify that Qt installed correctly with `qmake --version`. As long as it recognizes this command, you're good to go.
3. Make a note of the directory listed in the output of the `qmake --version` command. This is the location of the QMake executable, which you will need later. The default directory for Ubuntu is `/usr/lib/x86_64-linux-gnu`
4. Open Qt Creator for the first time.
5. Go to `Tools > Options`.
6. In the `Kits` window, click on the `Qt Versions` tab.
7. Click `Add...`, and select the QMake executable located in the location found in Step 3, then `/qt5/bin/`. So if your original location was `/usr/lib/x86_64-linux-gnu`, then the QMake executable will be located at `/usr/lib/x86_64-linux-gnu/qt5/bin/`.
8. Once added, the Qt version you installed should show up under `Manual` in the `Qt Versions` tab.
9. Go back to the `Kits` tab, click on `Desktop (default)` under `Manual`, and scroll down until you find `Qt version`. Click on the dropdown menu, and select the Qt version you just added. Click `Apply` and `Ok`.
10. Go to `File > Open Project` and find and select the `starrtracker.pro` file inside of the cloned Git repository from Step 1. This will open StarrTracker in Qt Creator.
11. To make sure everything works correctly, first go to `Build > Build All`. This will compile the project using a combination of QMake, Make and g++.
12. Finally, run the project with `Build > Run`. This should open up the GUI for StarrTracker. If so, then congrats, you have successfully set up the development environment!

This procedure was found [on StackOverflow here, if you want more info.](https://stackoverflow.com/questions/26499404/qtcreator-no-valid-kits-found/57352501#57352501)

## (Optional) Part 3: Recommended Settings
Out of the box, Qt Creator has a couple of strange settings that won't inhibit you from working on the project but I highly recommend tweaking them.
- To make the sources/headers/forms folders in the editor automatically update with any external file changes, go into the Options menu, go to the `Environment` menu, and change `When files are externally modified` dropdown menu to `Reload All Unchanged Editors`.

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

# Quirks with Qt Creator
Qt Creator is, to be completely honest, a terrible IDE and we do not recommend anyone use it seriously. It plays an integral role in the build process of StarrTracker because it automatically tracks dependencies and creates a makefile to be used to compile the project.

- Qt Creator, for some reason, doesn't support moving files around. In order to move files into different folders, you must:
  1. Creating the folder you want to move a file into, if it doesn't already exist.
  2. Right-click on the file in the Qt Creator editor and select "Rename".
  3. If you have a file called `Class.cpp` and you want to move it from the root directory into a folder called `/code/`, you would rename the file from `Class.cpp` to `/code/Class.cpp`. This will move the file into the folder without breaking any of the dependencies.