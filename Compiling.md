# Compiling

Compiling is done using CMake.

## Platforms

### MSYS/Mingw

1. `mkdir build`
2. `cd build`
3. `cmake -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/my/libs/path -DCMAKE_BUILD_TYPE=Debug -DBUILD_SHARED_LIBS=0 ..`

## About CMake arguments

CMAKE_BUILD_TYPE can be one of the following:
* Debug
* Release
* None

BUILD_SHARED_LIBS can be set to 1 for building shared libraries. 0 Will build static.
CMAKE_INSTALL_PREFIX can be set to tell where the headers and libraries should be installed (lib/include subdirs). Eg. -DCMAKE_INSTALL_PREFIX=/usr/local/