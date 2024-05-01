1 : Install msys64.

2 : Open msys64 and execute the following command to install dependencies:

      pacman -S unzip make git mingw-w64-i686-gcc mingw-w64-x86_64-gcc mingw-w64-i686-glew mingw-w64-x86_64-glew mingw-w64-i686-SDL2 mingw-w64-i686-SDL mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL python3

3 : Close msys64.

4 : Add environment variables:

      Create an environment variable named python3 with the variable path set to "YOURmsys64PATH/usr/bin/python3.exe".
      Create an environment variable named make with the variable path set to "YOURmsys64PATH/usr/bin/make.exe".
      Create an environment variable named cc with the variable path set to "YOURmsys64PATH/mingw64/bin/gcc.exe".

5 : Add the following paths to the Path environment variable:

      "YOURmsys64PATH/usr/bin"
      "YOURmsys64PATH/mingw64/bin"

6 : Restart Visual Studio Code if it is running.

7 : Press Ctrl + Shift + B in Visual Studio Code (make sure you're in the sm64ByCat workspace) and choose "Build Super Mario 64".