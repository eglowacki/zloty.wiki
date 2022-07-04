### 2017 and 2019 compiler cmake options  
`cmake . -G"Visual Studio 16 2019" -Ax64`  
`cmake . -G"Visual Studio 15 2017 Win64"`  
`devenv <nameof solution file> /build <Debug/Release option>`  
* `msbuild <name_of_solution_file> -p:Configuration=<Debug/Release>;Platform=x64`  
  * `msbuild YagetCore-Test.sln -p:Configuration=Debug;Platform=x64 -m`  
  * `msbuild YagetCore-Test.sln -p:Configuration=Release;Platform=x64 -m`  
Recommended to create `build` or `builds` folder, `cd` there and then execute:  
`cmake ../ -G"Visual Studio 15 2017 Win64"`  
`cmake ../ -G"Visual Studio 16 2019" -Ax64`  
`cmake --build . --config Debug`  
`cmake --build . --config Release`  
`cmake --build . --config Release --target <project_name>`  
To rebuild cmake files, execute `del CMakeCache.txt`  
***  
**Building for: Visual Studio 15 2017 Win64:**  
The C/CXX compiler identification is MSVC `19.16.27032.1`  
C:/Program Files (x86)/Microsoft Visual Studio/2017/Community/VC/Tools/MSVC/**14.16.27023**/bin/Hostx86/x64/cl.exe  

**Building for: Visual Studio 16 2019**  
The C/CXX compiler identification is MSVC `19.22.27905.0`  
C:/Program Files (x86)/Microsoft Visual Studio/2019/Community/VC/Tools/MSVC/**14.22.27905**/bin/Hostx64/x64/cl.exe  

**VC++ Notes**  
To enable multi-core compile:  
Hello, in VS2019 16.3. We have added an experimental feature to address this issue. We will probably do a longer blog post talking about it. Here is the short version. These are environment variables to enable the feature.  
`set UseMultiToolTask=true // master switch`  
`set EnforceProcessCountAcrossBuilds=true // enforce max CL`  
`set MultiProcMaxCount=### // max number of jobs, default eqs # logical processors`  
Sample for VS Extension/Addin [link](https://docs.microsoft.com/en-us/visualstudio/extensibility/extensibility-hello-world?view=vs-2019)  
[Use the Microsoft Unit Testing Framework](https://github.com/MicrosoftDocs/visualstudio-docs/blob/master/docs/test/how-to-use-microsoft-test-framework-for-cpp.md)  

**Customize Debugging in Visual Studio 2019**  
Use `default.natstepfilter` file and add these lines:  
(located at: `c:\Program Files (x86)\Microsoft Visual Studio\2019\Community\Common7\Packages\Debugger\Visualizers`)  
`<Function><Name>pybind11::detail::object_api<.*>::attr</Name><Action>NoStepInto</Action></Function>`  
`<Function><Name>pybind11::detail::collect_arguments.*</Name><Action>NoStepInto</Action></Function>`  
`<Function><Name>pybind11::detail::object_api<.*>::derived</Name><Action>NoStepInto</Action></Function>`  
`<Function><Name>pybind11::detail::accessor.*</Name><Action>NoStepInto</Action></Function>`  

**Debugging Python and C++**  
![Python Debugging](https://user-images.githubusercontent.com/16438422/79522229-03372880-8010-11ea-9f7f-ed5e5096b04f.png)  
1. Turn off **Enable Just My Code** checkbox.  
1. Select project for python debugging.  
1. Select **Python/Native Debugging** from combo box.  

**VC++ build in Macros**  
https://docs.microsoft.com/en-us/cpp/build/reference/common-macros-for-build-commands-and-properties?view=msvc-170