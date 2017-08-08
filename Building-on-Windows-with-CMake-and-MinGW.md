## Compile
Follow these steps (tested on Windows 7):

1. Download and execute the [CMake Win32 Installer](http://www.cmake.org/download/). Make sure to set the PATH variable for the current user or system wide during installation.
1. Download and install [mingw-w64](http://mingw-w64.yaxm.org/doku.php/download/mingw-builds). Make sure you choose the i686 (32 bit) version (leave other options at the defaults).
1. Download and install [GitHub Desktop](https://desktop.github.com/). Add the git command line program located in the folder `C:\Users\GEAPOH\AppData\Local\GitHubDesktop\app-0.7.2\resources\app\git\cmd` to the PATH variable. The git program is used to insert the version string during compile time.
1. Clone the [Convpot](https://github.com/ahpohl/convpot) git repository to your local computer.
1. Locate the ODBC dynamic library bundled with Windows and copy the file `odbc32.dll` to the convpot\odbc project folder. The 32 bit version of the library is located in the C:\Windows\SysWOW64 folder (on 64 bit Windows) or C:\Windows\System32 (on 32 bit Windows). The dynamic library is needed during linking of the executable. 
1. Open a MinGW shell by running `mingw-w64.bat`. Navigate to the folder where you just put convpot.
1. Execute the following commands:
```
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```
If all goes well you should now have `convpot.exe`.

## Create zip installer
Optionally create a zip archive with binaries, documentation and examples:
```
cd build
mingw32-make package
```
The zip file `convpot-x.y.z-win32.zip` is located in the build folder.