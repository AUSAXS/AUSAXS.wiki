AUSAXS utilizes the custom plot format `.plot`. These are highly customizable text files, containing a simplified description of each part of a plot.

If you use the graphical version of AUSAXS, these files should have been automatically converted to images. Alternatively, if you use the terminal version, you must manually perform this conversion. 

To convert a `.plot` file to an actual image, simply do the following: 
* _Windows_: Run the executable `plot.exe` from the folder containing the files. 
* _MacOS & Linux_: Run the python script `python scripts/plot.py` from the folder containing the files. 

The script also takes an optional argument specifying the path. It will iteratively search through nested folders for `.plot` files. 

> [!NOTE]
> The script only recurses 3 folders deep, and skips folders with more than 30 items for safety.

## Customizing the plots
Minor modifications can easily be made on the plots. To understand how, we first have to understand the file format itself.  

The file itself contains a number of curve data sections, each starting with an identifier. A typical curve is stored as:

```
PlotDataset
x1 y1 yerr1
x2 y2 yerr2
...

PlotOptions
color tab:orange
logx 1
logy 0
...
```
Here, the `PlotDataset` section contains the data itself, while the `PlotOptions` section contains information on how it should be plotted.