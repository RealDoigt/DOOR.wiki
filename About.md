(français)[https://github.com/RealDoigt/raylib_misc/wiki/About-(fr.ca)]
# About
raylib_misc is an object oriented wrapper, abstraction layer and miscellaneous utility library which can be mostly used as a replacement to directly using raylib-d. You still need raylib-d, because raylib_misc uses it internally, but you don't usually have to use it most of the time.

## Project Goals
The goal of the project is to make development for games using raylib a bit easier by introducing general usability wrappers and functions which work well in any game. This project grows on a "Doigt needs this" basis and thus, it will continue to evolve forever as long as Doigt continues to make games.

In the long term future, raylib_misc will be using draylib as a backend instead of raylib-d and this may come with some modules disappearing or fundamentally changing when it happens.

## Examples
There aren't many examples of real use of raylib_misc at the moment save for [Alien-Hack](https://github.com/RealDoigt/Alien-Hack-D), which is a work in progress game for the Steam Deck.

## Tooling
There are some useful shell scripts that have come out for making the installation and update of raylib_misc a comfortable experience:
* [REDSE](https://github.com/RealDoigt/raylib-d-setup-environment-script/blob/main/redse.sh) is the current raylib_misc installer for Linux. It can also optionally install a vanilla raylib-d project. It is on the verge of being obsolete for both of its functions and cannot be recommend for the installation of a vanilla setup anymore unless the official raylib-d install script fails, in which case, you may be forced to modify the script to fetch more the up to date raylib binaries or specifically modify the dub add command to make it fetch raylib-d 4.0.0 instead.
* [RMPI](https://github.com/RealDoigt/RMPI) is the newer installer, it does a bit more than the previous installer and is the one that will be updated and maintained into the future.
* update_rm.sh is a shell script for updating raylib_misc or testing different branches of the project. It is automatically installed by RMPI.