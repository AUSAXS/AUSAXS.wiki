AUSAXS utilizes the custom plot format `.plot`. These are highly customizable text files, containing a simplified description of each part of a plot.

If you use the graphical version of AUSAXS, these files should have been automatically converted to images. Alternatively, if you use the terminal version, you must manually perform this conversion. 

To convert a `.plot` file to an actual image, simply do the following: 
* _Windows_: Run the executable `plot.exe` from the folder containing the files. 
* _MacOS & Linux_: Run the python script `python scripts/plot.py` from the folder containing the files. 

The script also takes an optional argument specifying the path. It will iteratively search through nested folders for `.plot` files. 

## Customizing the plots