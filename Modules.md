https://github.com/wqking/eventpp

https://github.com/qlibs/mp

https://github.com/bombela/backward-cpp

https://github.com/ArthurSonzogni/FTXUI?tab=readme-ov-file


## General Note:  

Suggested folder layout
```
Dependencies
    |
    -- flatbuffers
    -- <other libraries>
    |
    -- builds
        |
        -- flatbuffers
        -- <other libraries>
```
  
```
cmake ../../flatbuffers -G"Visual Studio 18 2026" -Ax64 -Wno-dev
cmake --build . --config Debug
cmake --build . --config Release
```

  
`cmake ../../flatbuffers -G"Visual Studio 17 2022" -Ax64 -Wno-dev`  
 
`cmake . -G"Visual Studio 15 2017 Win64"`  
`cmake . -G"Visual Studio 16 2019"`  
* To rebuild cmake files, execute `del CMakeCache.txt`.  
* Recommended to create `build` or `builds` folder, cd there and then execute:  
  * `cmake ../ -G"Visual Studio 17 2022" -Ax64 -Wno-dev`  
  * `cmake ../ -G"Visual Studio 16 2019" -Ax64`  
  * `cmake ../ -G"Visual Studio 15 2017 Win64"`  
  * `cmake ../ -G"Visual Studio 15 2017 Win64" -Ax64`  
  * `cmake --build . --config Debug`
  * `cmake --build . --config Release`
  * Build `devenv <name of solutions file> /build <Debug/Release option>`  
      `devenv Coordinator.sln /build Debug`  
      `devenv Coordinator.sln /build Release`  
* Deployment command line as a tool in VC++:  
   `$(YAGET_ROOT_FOLDER)\DevTools\DependencyDeployment\deploy.py --root=$(YAGET_ROOT_FOLDER) --configuration=$(Configuration) --destination=$(YAGET_RUN_FOLDER) --metafile=$(ProjectDir)$(TargetName).deployment`  
* Simplified command line options:  
   `build.py --metafile=Modules --silent`
***  
## Libraries to look
* https://github.com/marktsuchida/vcxproj-stream-editor
* https://github.com/ggerganov/imtui

## Libraries used by Yaget

|Name|Version|Prop Sheet|Projects to Build|Notes|
|---|---|---|---|---|
| [Assimp](http://www.assimp.org) | `4.1.0` | `yaget.assimp.props` | `cmake . -DASSIMP_BUILD_ZLIB=ON -G"Visual Studio 17 2022" -A x64` |[link](https://github.com/eglowacki/zloty/wiki/Modules/#build-steps) |
| [DirectXTK](https://github.com/Microsoft/DirectXTK) | `June 30, 2019` | `yaget.DXTK.props` | DirectXTK_Desktop_2019.vcxproj |
| [DirectXTek](https://github.com/Microsoft/DirectXTek) | `August 21, 2019` | `yaget.DirectXTex.props` | DirectXTex\DirectXTex_Desktop_2019_Win10.vcxproj |
| [Bullet](https://github.com/bulletphysics/bullet3) | `2.8.4` | `yaget.Bullet.props` | build3/vs2010/0_Bullet3Solution.sln |
| [nlohmann Json](https://github.com/nlohmann/json/releases) | `3.7.0` | `yaget.nlohmann_json.props` | Includes only library |
| [flatbuffers](https://github.com/google/flatbuffers) | `1.11.0` | `yaget.flatbuffers.props` | `cmake ../ -G"Visual Studio 17 2022" -A x64` |
| [UnitTest++](https://github.com/unittest-cpp/unittest-cpp/wiki) | `2.0.0` | `yaget.UnitTest++.props` | `cmake ../ -G"Visual Studio 17 2022" -A x64` |

***
# Assimp  
From: [assimp web page](http://www.assimp.org/)  
Version in Use: `4.1.0`  
Property Sheet: `yaget.assimp.props`  
## Build Steps  
* If no zlib then use `-D` option:  
  * `cmake . -DASSIMP_BUILD_ZLIB=ON -G"Visual Studio 15 2017 Win64"`  
  * `cmake . -DASSIMP_BUILD_ZLIB=ON -G"Visual Studio 16 2019"`  
Notes:  
`HOW TO GET BASIC SHAPES (SPHERE, CUBE, ...) EASILY`  
`You can simply use the NFF (Neutral File Format) for this task. NFF is quite a simple, text-based format that allows you to create spheres, cones and cylinders with just a single line. To get a sphere with position (x,y,z) and radius r, use a file with this contents:`  
`testsphere.nff`  
`--- begin of file`  
`s x y z r`  
`--- end of file` 
`The full specification of the NFF format can be found here. However, ASSIMP extends this specification and supports more basic shapes, including all platonic solids ('#' starts a comment line):`  
`testplatonicsolids.nff`  
`--- begin of file`  
`# A tetrahedron at -10 0 0 with a 'radius' of 2`  
`tet -10 0 0 2`  
`# A cube at -7 0 0 with a 'radius' (a/2) of 2`  
`hex -7 0 0 2`  
`# An octahedron at -4 0 0 with a 'radius' of 2`  
`hex -4 0 0 2`  
`# A dodecahedron at -1 0 0 with a 'radius' (a/2) of 2`  
`hex -1 0 0 2`  
`# An icosahedron at 2 0 0 with a 'radius' (a/2) of 2`  
`# This is a non-tesselated sphere. 'tess' sets the number of subdivisions.`  
`# The default value for spheres is 4.`  
`tess 0 s 2 0 0 2`  
`--- end of file`  
`(the 'radius' is the radius of the respective circumscribed sphere)`  
***  
# DirectXTK  
From: [DirectXTK web site](https://github.com/Microsoft/DirectXTK)  
Version in Use: `June 30, 2019`  
Property Sheet: `yaget.DXTK.props`  
## Build Steps  
* DirectXTK_Desktop_2017_Win10.sln  
* DirectXTK_Desktop_2019_Win10.sln  
    * DirectXTK_Desktop_2019.vcxproj  
***  
# DirectXTex  
From: [DirectXTek web site](https://github.com/Microsoft/DirectXTek)  
Version in Use: `August 21, 2019`  
Property Sheet: `yaget.DirectXTex.props`  
## Build Steps  
* DirectXTek_Desktop_2017_Win10.sln  
* DirectXTek_Desktop_2019_Win10.sln  
    * DirectXTex\DirectXTex_Desktop_2019_Win10.vcxproj  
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
Version in Use: `3.7.0`  
Property Sheet: `yaget.nlohmann_json.props`  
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
***  
# imGui  
From: [imGui web site](https://github.com/ocornut/imgui)  
Version in Use: `1.74`  
Property Sheet: `yaget.imgui.props`  
## Build Steps  
* Include files directly in a project  
***  
# boost  
From: [boost web site](https://www.boost.org)  
Version in Use: `1.74.0`  
Property Sheet: `yaget.boost.props`  
## Build Steps  
		Run 'x64 Native Tools Command Prompt for VS 2017'  
		Go to boost_1_74_0 and execute:  
			bootstrap  
			.\b2			// This will build entire library, use options below to constrain what configuration types you want to build  
						// as of December 2019, it seems that .\b2 command build both, debug and release. I have not checked it other configurations were build at that time  
		Build as static  
			b2 -j8 address-model=64 architecture=x86 link=static threading=multi runtime-link=shared --build-type=complete stage variant=debug  
			b2 -j8 address-model=64 architecture=x86 link=static threading=multi runtime-link=shared --build-type=complete stage variant=release  
		Build as thread lib as dynamic  
			b2 -j8 address-model=64 architecture=x86 link=shared threading=multi runtime-link=shared --with-thread --build-type=minimal stage variant=debug  
			b2 -j8 address-model=64 architecture=x86 link=shared threading=multi runtime-link=shared --with-thread --build-type=minimal stage variant=release  
***  
# Python  
From: [Python web site](https://www.python.org/)  
Version in Use: `3.8.2`  
Property Sheet: `yaget.Python`  
## Build Steps  
cd to PCbuild\  
run build.bat -c Debug -p x64  
    build.bat -c Release -p x64  
***  
# {fmt}  
From: [fmt web site](https://github.com/fmtlib/fmt)  
Version in Use: `6.2.0`  
Property Sheet: `yaget.fmt`  
## Build Steps  
Supports cmake  

***
> 