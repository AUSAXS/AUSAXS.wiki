# Running the programs
Getting our programs to run on some platforms can be somewhat tricky. Please refer to the following if you encounter any issues. 

## Windows
The Microsoft SmartScreen filter will likely warn you about running AUSAXS the first time you try to run it. Avoiding this notice requires a yearly fee to sign our program, which we have opted not to pay. You should be able to ignore this warning by clicking "More information", where you will be able to override the warning. 

We do not recommend using this strategy for software other than AUSAXS. 

## MacOS
Apple do not want their users to run programs compiled outside their own developer environment, which requires a yearly fee to participate in. Since we have opted not to pay this, you have to do one of the following to make AUSAXS runable: 

* Graphical interface: Control-click the program and hit 'open'. You should now be able to override the security warning. 
* Terminal: `chmod +x <program>`.

The latter can be used for both the terminal and GUI targets, after which they can be executed using `./<program>`

We do not recommend using this strategy for software other than AUSAXS. 

## Linux
Usually, there are no issues on this platform. Perhaps you simply lack the permissions to execute the program? Try marking them as executable: 
`chmod +x <program>`

Still experiencing problems? Contact us at klytje@inano.au.dk