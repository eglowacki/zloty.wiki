## General Note:
`cmake . -G"Visual Studio 15 2017 Win64"`

`cmake .. -G"Visual Studio 15 2017 Win64"`

`cmake . -G"Visual Studio 16 2019"`

`cmake .. -G"Visual Studio 16 2019"`


***
# Assimp

From: [assimp web page](http://www.assimp.org/)

Version in Use: `3.3.1`

Property Sheet: `yaget.assimp.props`

## Build Steps
* `cd` to assimp folder.
* To use default compiler just execute `cmake .` otherwise specify compiler option `cmake . -G"Visual Studio 15 2017 Win64"`
* To rebuild cmake files, execute `del CMakeCache.txt`.
* If no zlib then: `cmake . -DASSIMP_BUILD_ZLIB=ON -G"Visual Studio 15 2017 Win64"`
* When opening solution disable `gtest` and `unit` builds in Configuration Manager.

***

# DirectXTK

From: [DirectXTK web site](https://github.com/Microsoft/DirectXTK)

Version in Use: `July 18, 2016`

Property Sheet: `yaget.DXTK.props`

## Build Steps
* Build DirectXTK_Desktop_2015_DXSDK.sln

***

# Bullet

From: [Bullet web site](https://github.com/bulletphysics/bullet3)

Version in Use: `2.8.4`

Property Sheet: `yaget.Bullet.props`

## Build Steps
* Build build3/vs2010/0_Bullet3Solution.sln
***
# nlohmann Json

From: [nlohmann Json web site](https://github.com/nlohmann/json/releases)

Version in Use: `3.6.1`

Property Sheet: `yaget.nlohmannj_ason.props`

## Build Steps
* Includes only library

***
# flatbuffers

From: [flatbuffers web site](https://github.com/google/flatbuffers)

Version in Use: `1.11.0`

Property Sheet: `yaget.flatbuffers.props`

## Build Steps
* `cmake . -G"Visual Studio 15 2017 Win64"`

***
# UnitTest++

From: [UnitTest++ web site](https://github.com/unittest-cpp/unittest-cpp/wiki)

Version in Use: `2.0.0`

Property Sheet: `yaget.UnitTest++.props`

## Build Steps
* `cmake . -G"Visual Studio 15 2017 Win64"`

