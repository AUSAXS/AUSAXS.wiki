Recent precompiled executables are available for Windows & Linux in the [releases](https://github.com/klytje/AUSAXS/releases). If you prefer compiling the library by yourself, this is also fairly straigtforward, requiring only that `curl` is available on the system. Since the codebase is written in modern `C++20`, a recent compiler supporting this is also required. 

### Linux
1. Make sure you have the prerequisites installed  
`apt-get install cmake make g++ libcurl4-openssl-dev`

2. Clone this repository  
`git clone https://github.com/klytje/AUSAXS.git`.

3. Run the build command  
`make build`

4. Compile your choice of executable  
`make intensity_fitter`

### Windows
1. Make sure CURL and OpenSSL are available on your system, e.g. through vcpkg

2. Download or clone this repository
`git clone https://github.com/klytje/AUSAXS.git`.

3. Compile your choice of executable. Note that this is very memory-intensive with the MSVC compiler, requiring 12GB+ of available memory due to their inefficient handling of constant expressions. 

### Mac
Mac is not officially supported since I don't have a machine available for testing. You can try to follow the Linux steps with the most recent Clang compiler. Please report back if this works. 

### Dependencies
The following are automatically fetched by CMake:
*	[Elements](https://github.com/cycfi/elements), for the graphical user interface.
	*	[Native File Dialog Extended](https://github.com/btzy/nativefiledialog-extended), for the file dialogues. 
*	[Generalized Constant Expression Math](https://github.com/kthohr/gcem), for constexpr math support beyond GCC. 
*	[BSThreadPool](https://github.com/bshoshany/thread-pool), for multithreading. 
*	[CLI11](https://github.com/CLIUtils/CLI11), for interpreting command line arguments. 
*	[dlib](https://github.com/davisking/dlib), for their fitting routine. 
*	[Catch2](https://github.com/catchorg/Catch2), for running tests.
*	[backward-cpp](https://github.com/bombela/backward-cpp), for better stacktraces in debug builds. 