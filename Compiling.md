# Compiling

Compiling is done using CMake.

## Platforms

### MSYS/Mingw

1. `mkdir build`
2. `cd build`
3. `cmake -G "MSYS Makefiles" -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=0 ..`

## About CMake arguments

CMAKE_BUILD_TYPE can be one of the following:
* Debug
* Release
* RelWithDebInfo 
* MinSizeRel
* None

BUILD_SHARED_LIBS can be set to 1 for building shared libraries. 0 Will build static.
