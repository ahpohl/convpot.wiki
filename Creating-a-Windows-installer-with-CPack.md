Follow these instructions:

1. Download and install [NSIS](http://nsis.sourceforge.net/Download), the Nullsoft Scriptable Install System.
1. Execute the following commands:
```
cd build
mingw32-make package
```
or
```
cd build
mingw32-make
cpack ..
```

The windows installer package `convpot-x.y.z-win32.exe` is located in the build folder.
 