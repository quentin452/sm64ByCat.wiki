1 : Install msys64

2 : Open msys64 and put this command to install dependencies

      pacman -S unzip make git mingw-w64-i686-gcc mingw-w64-x86_64-gcc mingw-w64-i686-glew mingw-w64-x86_64-glew mingw-w64-i686-SDL2 mingw-w64-i686-SDL mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL python3

3 : close msys64

4 : add environement variables named python3 with variable path "YOURmsys64PATH/usr/bin/python3.exe" + named make with variable path "YOURmsys64PATH/usr/bin/make.exe"

5 : add a path YOURmsys64PATH/usr/bin to Path environment variable

6 : restart Visual Studio Code if he is running

7 : type ctrl + shift + b in Visual Studio Code (need to be in the sm64ByCat workspace) and choose Build Super Mario 64