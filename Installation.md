[français](https://github.com/RealDoigt/raylib_misc/wiki/Installation-(fr.ca))
# Installation
Setting up a raylib_misc project is not hard, but there are multiple ways to go about it.

## On Linux
### Using REDSE
The [raylib-d Setup Environment Script](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/main/redse.sh) is the current installer for raylib_misc. As you'll see, it has its limitations unfortunately.

1. The first things you want to do is make a folder for your project and download the installation script there. 
2. Edit [line 83](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/3887acf980983332721367c7e8310eb96185ece3/redse.sh#L83) of the script from `dub add raylib-d` to `dub add raylib-d@4.0.0`
3. Run the script and select the 'y' option when prompted with "Use Doigt's raylib_misc utilities?".
4. [Download](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) the raylib_misc source code from github. Put the lib folder from the zip inside the source folder of your project (and rename it to raylib_misc).
5. You're done!

The script doesn't configure your .gitignore for you unfortunately, so as an optional step, you should create a .gitignore file at the root of your project with the following contents:
```.gitignore
source/raylib_misc/*
< your project's name >
.dub
``` 
### Using RMPI
The raylib_misc Project Installer (RMPI) is going to be the new official installer for raylib_misc. However it is untested and the current structure of project is not quite ready for this new installation script. It should replace REDSE sooner or later.

1. The first things you want to do is make a folder for your project, then [download](https://github.com/RealDoigt/RMPI/archive/refs/heads/main.zip) and unzip the installation script there.
    * If you want to install the updater, you'll have to manually fetch it from [Alien-Hack](https://github.com/RealDoigt/Alien-Hack-D/blob/pr%C3%A9paration-pour-dub/data/update_rm.sh)'s "preparation for dub" branch for now.
    * For the script to work properly, all the files inside the zip need to be on the project's root level. Keep that in mind when you unzip the contents of that file.
2. Run the script.
3. You're done!

### Manually
The description of this method assumes the reader has sufficient technical knowledge.

1. Make a folder for your project.
2. Run the `dub init` command and install raylib-d 4.0.0
   * Alternatively, you can type `dub add raylib-d@4.0.0` if you forgot do add the binding during the init process.
3. [Download](https://github.com/raysan5/raylib/releases/tag/4.0.0) the raylib binaries (version 4.0.0) for Linux.
4. Unzip the contents and move the folders `lib` and `include` to the root level of your project folder.
   * If you want a shared setup, you'll obviously have to place the raylib folder elsewhere, in the usual place you put them on your system.
   * Depending on the setup you're going for, you may have to remove the .so files in the lib folder for the project to compile.
5. Edit your dub.json or dub.sdl so that the raylib binaries are linked in properly.
6. [Download](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) the raylib_misc source code from github. Put the lib folder from the zip inside the source folder of your project.
   * Alternatively, you may want to use dub's `add-local` command.
7. Optionally, you could edit the .gitignore file at the root of your project to add `source/raylib_misc/*` if you didn't use `add-local` to install the raylib_misc library.
8. You're done!

## On Windows
Note: raylib_misc has never been tested on Windows and it is not a supported platform. Please consider switching to Linux or using a Linux VM if you want official support.

### Using the Linux methods above
Some adapting will be required, but it should be possible to use the methods above if you have WSL installed on your system or some other unix emulator like Cygwin and MSYS2.

### The native approach
1. Install raylib-d using the official [raylib-d installation guide](https://github.com/schveiguy/raylib-d#installation).
2. [Download](https://github.com/RealDoigt/raylib_misc/archive/refs/heads/main.zip) the raylib_misc source code from github. Put the lib folder from the zip inside the source folder of your project (and rename it to raylib_misc).

## On other systems
Note: raylib_misc has never been tested on other operating systems. Linux is the only officially supported platform. Please consider switching to Linux or using a Linux VM if you want official support.

With some adapting, most other systems which can run bash scripts should be able to use the first two Linux methods described here. In REDSE, you'll need to modify the lines 65 and 69 to 71. In RMPI, the lines to modify are 54 and 58 to 64. If you adapt RMPI to your system, please consider making a pull request on its repository.