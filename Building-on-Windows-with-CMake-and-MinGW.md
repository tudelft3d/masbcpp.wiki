Follow these steps (tested on Windows 8.1):

1. download and execute the [CMake Win32 Installer](http://www.cmake.org/download/). Make sure to set the PATH variable during installation
1. download and install [mingw-w64](http://mingw-w64.yaxm.org/doku.php/download/mingw-builds). The default options work
1. add the mingw-w64 programs to the system PATH variable (eg. append this string `C:\Program Files (x86)\mingw-w64\i686-4.9.2-posix-dwarf-rt_v4-rev2\mingw32\bin`)

1. download masbcpp using git or by downloading a zip archive and unzipping it
1. open a Windows PowerShell and navigate to the folder where you just put masbcpp
1. execute the following commands:
```
mkdir build
cd build
cmake .. -G "MinGW Makefiles"
mingw32-make
```
If all goes well you should now have the masbcpp programs `compute_ma.exe` and `compute_normals.exe`.