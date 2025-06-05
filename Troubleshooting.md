Getting the programs to run on some platforms can be somewhat tricky. Please refer to the following if you encounter any issues. 

## Windows
The Microsoft SmartScreen filter may warn you about potential security risks when running AUSAXS for the first time. You should be able to ignore this warning by clicking "More information", where you will be able to override the warning. Removing this notice from our end requires a yearly fee to sign our program, which we are currently unable to support. 

> [!WARNING]
> You should only ignore SmartScreen warnings for software you trust! AUSAXS is completely open source, so if you have any security concerns, you are free to check the code. 

## MacOS
The GUI binaries are compiled against specific MacOS versions, which are usually not backwards compatible. We strive to compile against the [oldest MacOS versions](https://github.com/actions/runner-images?tab=readme-ov-file#available-images) available for both CPU architectures on GitHub.

Should you encounter any issues with the architecture-specific programs, we recommend using the universal binaries, which are compiled without GUI support and should therefore be compatible with significantly older versions of MacOS. In case these also do not work, you can try to compile the software yourself as described [here](https://github.com/AUSAXS/AUSAXS/wiki/Compilation-&-installation#macos).

## Linux
Usually there are no issues on this platform. Perhaps you simply lack the permissions to execute the program? Try marking them as executable: 
`chmod +x <program>`

Still experiencing problems? Please create a [discussion thread](https://github.com/AUSAXS/AUSAXS/discussions) with more information. 