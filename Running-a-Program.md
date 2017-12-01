Instead of constantly recompiling with multiple commands, we use the industry's standard for compilation: CMake. To compile a program with CMake, you need to navigate to a folder which contains a file called `CMakeLists.txt`, then follow the steps below.

1. `mkdir bin`
2. `cd bin`
3. `cmake ..`
4. `make`

If successful, the last line of output from the last command will look like `[100%] Built target main.exe`. In this example, you can run the program with the following command (plus any other arguments you might want to supply.

5. `./main.exe`