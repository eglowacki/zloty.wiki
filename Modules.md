# Assimp

From: [assimp web page](http://www.assimp.org/)

Version in Use: `3.3.1`

Property Sheet: `yaget.assimp.props`

## Build Steps
* `cd` to assimp folder.
* To use default compiler just execute `cmake .` otherwise specify compiler option `cmake -G"Visual Studio 15 2017 Win64"`
* To rebuild cmake files, execute `del CMakeCache.txt`.
* If no zlib then: `cmake . -DASSIMP_BUILD_ZLIB=ON -G"Visual Studio 15 2017 Win64"`
* When opening solution disable `gtest` and `unit` builds in Configuration Manager.
