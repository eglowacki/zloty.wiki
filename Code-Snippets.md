## Isio Networking ##

* Send a string via UDP to the specified destination
```
using namespace boost::asio;
//
// Send a string via UDP to the specified destination
// ip addresss at the specified port (point-to-point
// not broadcast)
//
bool send_udp_message(const std::string& message, const std::string& destination_ip,
						const unsigned short port) {
	io_service io_service;
	ip::udp::socket socket(io_service);
	// Create the remote endpoint using the destination ip address and
	// the target port number.  This is not a broadcast
	auto remote = ip::udp::endpoint(ip::address::from_string(destination_ip), port);
	try {
	
		// Open the socket, socket's destructor will
		// automatically close it.
		socket.open(boost::asio::ip::udp::v4());
		// And send the string... (synchronous / blocking)
		socket.send_to(buffer(message), remote);
	
	} catch (const boost::system::system_error& ex) {
		// Exception thrown!
		// Examine ex.code() and ex.what() to see what went wrong!
		return false;
	}
	return true;
}
```
To broadcast add those two lines:
```
socket_base::broadcast option(true);
socket.set_option(option);
```

## DX and GLM Math
Just to be pedantic -- the D3DX math library is row-major (in both array storage and mathematical conventions), but there's no reason to use it in the first place if you're already using GLM.

Both HLSL and GLSL (i.e. shaders in D3D/GL) use column-major array storage conventions by default, and both have no default mathematical row/column-majorness convention (that part is down to how you write your math).

If you use D3DX matrices with (default compiled) HLSL, then you have to transpose your matrices into column-major storage order before passing them to the shader, which is a pain. Ironically, GLM could then be argued to be a better fit :lol:

Some people also do the mental gymnastics of using column-major mathematical conventions in their HLSL code, but row major conventioms with D3DX. This "just works" because the HLSL code interprets the row-major-storage matrices as column-major-storage, which is an implicit (free) transpose, which cancels out the switching of maths conventions. That's mental though!

You can use the exact same matrix math under both GL and D3D - e.g. using column-major everywhere.
IMHO, if you're switching your conventions when you switch APIs, you're in for a world of hurt. Pick one set of conventions and stick with them.

The only annoying difference between GL and D3D is that a GL projection matrix (stupidly) needs to scale Z values into a -1 to 1 range, while a D3D projection matrix needs to scale Z values into a 0 to 1 range.
You can 'fix' a GL style projection matrix for use in D3D by concatenating it with a "scale z by 0.5" matrix and a "translate z by 0.5" matrix (or vice versa by concatenating with a "scale z by 2" matrix and a "translate z by -1" matrix). 


## Use std::string_view with printf
Everyone knows that printf outputs strings in a way that is%s(Please don’t format strings directly from strings.)%sSome parameters can also be accepted in the form of:%.Ns。 N stands for the number of output characters in the string, and the first three characters are the output.%.3s。 More powerful is that N can be a character.*The characters representing the output are passed in through parameters, so the way string_view is output through the printf family is

`printf("%.*s", int(sv.length()), sv.data());`

## How to update DB row
Sample 1 (for all rows):  
`UPDATE Products SET Price = Price + 50`  
Sample 2 (for a specific row):  
`UPDATE Products SET Price = Price + 50 WHERE ProductID = 1`  
Sample 3 (generic):  
`UPDATE {Table} SET {Column} = {Column} + {Value} WHERE {Condition}`  
Where:  
* `{Table}` - table name  
* `{Column}` - column name  
* `{Value}` - a number by which column's value should be increased or decreased  
* `{Condition}` - some condition if any  
## Multithreading DX11  
* The rendering thread is not the message-pump thread.  
* The thread executing a DXGI API is not the same thread that created the window.  
* [MSDND DX11 Link](https://docs.microsoft.com/en-us/windows/win32/direct3ddxgi/d3d10-graphics-programming-guide-dxgi)  
## Using initializer_list to print  
    // a generic lambda that prints its arguments to stdout  
    auto printer = [] (auto a, auto && ...args)  
    {  
        std::cout << a;  
        (void)std::initializer_list<int>  
        {  
            ((void)(std::cout << " " << args), 1)...  
        };  
        std::cout << "\n";  
    };  
## Calculate file checksum:  
    uint32_t checksum(std::ifstream& file)  
    {  
        uint32_t checksum = 0;  
        unsigned shift = 0;  
        for (uint32_t ch = file.get(); file; ch = file.get())
        {  
            checksum += (ch << shift);  
            shift += 8;  
            if (shift == 32)
            {  
                shift = 0;  
            }  
        }  
        return checksum;  
    }  
[IDXGI Factory Sample](https://cpp.hotexamples.com/examples/-/IDXGIFactory/-/cpp-idxgifactory-class-examples.html)  
## Clear Terminal  
### Filling:  
    CONSOLE_SCREEN_BUFFER_INFO Info  
    GetConsoleWindowInfo(ConsoleHandle, &Info);  
    SHORT Width = Info.srWindow.Right - Info.srWindow.Left + 1;  
    for ( SHORT N = Info.srWindow.Top ; N <= Info.srWindow.Bottom ; ++N )  
    {  
        DWORD Chars;  
        COORD Pos = { Info.srWindow.Left, N };  
        FillConsoleOutputCharacter(ConsoleHandle, ' ', Width, Pos, &Chars);  
        FillConsoleOutputAttribute(ConsoleHandle, attr, Width, Pos, &Chars);  
    }  
    COORD TopLeft = { Info.srWindow.Left, Info.srWindow.Top };  
    SetConsoleCursorPosition(ConsoleHandle, TopLeft);  
### Scrolling:  
    CONSOLE_SCREEN_BUFFER_INFO Info  
    GetConsoleWindowInfo(ConsoleHandle, &Info);  
    CHAR_INFO space;  
    space.Char.AsciiChar = ' ';  
    space.Attributes = attr;  
    SHORT Height = Info.srWindow.Bottom - Info.srWindow.Top + 1;  
    COORD Origin = { Info.srWindow.Left, Info.srWindow.Top - Height };  
    ScrollConsoleScreenBuffer(ConsoleHandle, &Info.srWindow, NULL, Origin, &space);  
    COORD TopLeft = { Info.srWindow.Left, Info.srWindow.Top };  
    SetConsoleCursorPosition(ConsoleHandle, TopLeft);  
## Import Python Module by String Name  
Use importlib to programmatically import modules  
The importlib provides a simple import_module function that accepts a string name with dot separators. It works just like a normal import except it uses a string to store the name. On import, the file is executed and the module object is returned. If you only need the code run on import it is not necessary to store the returned module.  

    import importlib  
    # Contrived example of generating a module named as a string  
    full_module_name = "mypackage." + "mymodule"  
    # The file gets executed upon import, as expected.  
    mymodule = importlib.import_module(full_module_name)  
    # Then you can use the module like normal  
    mymodule.func1()  
    mymodule.func2()  
## Python embedded distribution for Windows  
Jul 15, 2018  
Python is available as an embedded distribution for Windows. The distribution is a minimal, isolated build for redistribution as part of another application.  
These are my notes to install third-party packages for this version of Python using pip. This worked for both the 32-bit and 64-bit versions of Python 3.7.  
1. Download and extract either the 32-bit or 64-bit version of the embedded distribution (the ‘embeddable zip file’) from the Python website  
1. In the path configuration file (in the Python 3.7 distribution: ‘python37._pth’), uncomment the last line to `import site`  
1. Download get-pip.py and install `pip: > python get-pip.py`  
1. You can now install (and, by [2], import) third-party packages with: `> python -m pip install ...` where `...` is the list of package names  
## Adding Python and PythonPath to the Windows environment:  
**Add**  
    `PY_HOME: C:\Python27`  
    `PYTHONPATH: %PY_HOME%\Lib;%PY_HOME%\DLLs;%PY_HOME%\Lib\lib-tk;C:\another-library`  
**Append**  
    `path: %PY_HOME%;%PY_HOME%\Scripts\`  
