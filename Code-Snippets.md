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
Filling:  
CONSOLE_SCREEN_BUFFER_INFO Info  
GetConsoleWindowInfo(ConsoleHandle, &Info) ;  
SHORT Width = Info.srWindow.Right - Info.srWindow.Left + 1 ;  
for ( SHORT N = Info.srWindow.Top ; N <= Info.srWindow.Bottom ; ++N ) {  
	DWORD Chars ;  
	COORD Pos = { Info.srWindow.Left, N } ;  
	FillConsoleOutputCharacter(ConsoleHandle, ' ', Width, Pos, &Chars) ;  
	FillConsoleOutputAttribute(ConsoleHandle, attr, Width, Pos, &Chars) ;  
}  
COORD TopLeft = { Info.srWindow.Left, Info.srWindow.Top } ;  
SetConsoleCursorPosition(ConsoleHandle, TopLeft) ;  
Scrolling:  
CONSOLE_SCREEN_BUFFER_INFO Info  
GetConsoleWindowInfo(ConsoleHandle, &Info) ;  
CHAR_INFO space ;  
space.Char.AsciiChar = ' ' ;  
space.Attributes = attr ;  
SHORT Height = Info.srWindow.Bottom - Info.srWindow.Top + 1 ;  
COORD Origin = { Info.srWindow.Left, Info.srWindow.Top - Height } ;  
ScrollConsoleScreenBuffer(ConsoleHandle, &Info.srWindow, NULL, Origin, &space) ;  
COORD TopLeft = { Info.srWindow.Left, Info.srWindow.Top } ;  
SetConsoleCursorPosition(ConsoleHandle, TopLeft) ;  
Use importlib to programmatically import modules  
The importlib provides a simple import_module function that accepts a string name with dot separators. It works just like a normal import except it uses a string to store the name. On import, the file is executed and the module object is returned. If you only need the code run on import it is not necessary to store the returned module.  

Use importlib to programmatically import modules  
The importlib provides a simple import_module function that accepts a string name with dot separators. It works just like a normal import except it uses a string to store the name. On import, the file is executed and the module object is returned. If you only need the code run on import it is not necessary to store the returned module.  

Use importlib to programmatically import modules  
The importlib provides a simple import_module function that accepts a string name with dot separators. It works just like a normal import except it uses a string to store the name. On import, the file is executed and the module object is returned. If you only need the code run on import it is not necessary to store the returned module.  

## Import Python Module by String Name  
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
