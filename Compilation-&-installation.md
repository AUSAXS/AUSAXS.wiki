`AUSAXS` can be installed in three ways:  
1. [Installing the Python wrapper](#Installation-via-the-Python-wrapper),  
2. [Downloading the latest release](#Downloading-the-latest-GitHub-release), and  
3. [Compiling it yourself](#Compiling-the-library-yourself). 

### Installation via the Python wrapper. 

The latest version can be easily installed by running the following: 
```python
pip install pyausaxs[all]
```

See the [pyausaxs repository](https://github.com/AUSAXS/pyAUSAXS) for more information. 

### Downloading the latest GitHub release. 

Recent precompiled executables for all platforms are available in the [releases](https://github.com/klytje/AUSAXS/releases) section.

### Compiling the library yourself.  

If you prefer compiling the library yourself, this is also fairly straightforward, requiring only that `curl` is available on the system. Since the codebase is written in modern `C++20`, a recent compiler supporting this is also required. The compilation has been verified to work with GCC v11+, Clang v15+, and MSVC 2022+.

### Linux
1. Make sure you have the prerequisites installed  
`apt-get install cmake make g++ libcurl4-openssl-dev`

2. Clone this repository  
`git clone https://github.com/klytje/AUSAXS.git`.

3. Run the build command from the root directory  
`cmake -B build -S . -DCMAKE_BUILD_TYPE=Release`

4. Compile your choice of executable  
`cmake --build build --target saxs_fitter em_fitter -jX`  
where X is the number of worker threads.

5. (optional) For the GUI executables, you need a few additional dependencies.  
`sudo apt-get install pkg-config libcairo2-dev libgtk-3-dev libwebp-dev`  
`pip3 install matplotlib numpy scipy`  
Reinitialize `cmake` with GUI support:  
`cmake -B build -S . -DCMAKE_BUILD_TYPE=Release -DGUI=on`  
Then you can compile the GUI executables as:  
`cmake --build build --target saxs_fitter_gui em_fitter_gui -jX`

The Python libraries are required to use the built-in plotting tool, which is automatically invoked by the graphical interface. After installing these, you will be able to compile and use the `_gui` targets. 

### MacOS
1. Make sure both CMake and a recent compiler, e.g. Xcode, is available on your system  
`brew install cmake`

2. Follow step 2 through 4 from the Linux guide. 

3. (optional) For the GUI executables, you will additionally need the following dependencies:  
`brew install cmake curl pkg-config cairo fontconfig bzip2 expat zlib libpng webp`  
`pip3 install matplotlib numpy scipy`

### Windows
1. Make sure CURL is available on your system, e.g. through vcpkg  
`vcpkg install curl`

2. Download or clone this repository  
`git clone https://github.com/klytje/AUSAXS.git`.

3. Compile your choice of executable. Note that this can be very memory-intensive with the MSVC compiler. 

4. (optional) For the GUI executables, you need a few additional dependencies.  
`vcpkg install cairo libwebp`  

5. (optional) We will also need `Python` and some additional packages to use the built-in plotting tool. This step can optionally be skipped by downloading the `plot.exe` program from the releases and having it available in the `PATH`, which is a compiled binary of the script.  
`pip3 install matplotlib numpy scipy`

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