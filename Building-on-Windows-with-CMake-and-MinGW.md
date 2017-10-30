Follow these steps (tested on Windows 7):

1. Download and execute the [CMake Win32 Installer](http://www.cmake.org/download/). Make sure to set the PATH variable for the current user or system wide during installation.
1. Download and install [mingw-w64](http://mingw-w64.yaxm.org/doku.php/download/mingw-builds). Make sure you choose the i686 (32 bit) version (leave other options at the defaults).
1. Download and install [GitHub Desktop](https://desktop.github.com/). Add the folder `C:\Users\%USERNAME%\AppData\Local\GitHubDesktop\app-VERSION\resources\app-1.0.x\git\cmd` to the PATH variable for the current user or system wide. Note: "x" in the `git` path will change with updated GitHub Desktop versions. The `git` program is used by cmake to insert the git version string during compile time.
1. Clone the [Convpot git repository](https://github.com/ahpohl/convpot.git) to your local computer.
1. Locate the ODBC dynamic library bundled with Windows and copy the file `odbc32.dll` to the `odbc` project folder. The 32 bit version of the library is located in the `C:\Windows\SysWOW64` folder (on 64 bit Windows) or `C:\Windows\System32` (on 32 bit Windows). The dynamic library is needed during linking of the executable. 
1. Open a MinGW shell by running `mingw-w64.bat`. Navigate to the folder where you just put Convpot.
1. Copy CMake build file for Windows: `copy cmake\CMakeLists.txt.windows CMakeLists.txt`
1. Execute the following commands:
```
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```
If all goes well you should now have `convpot.exe`.