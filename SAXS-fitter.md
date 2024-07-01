_**Notice**: This tool is still in active development. Argument names are likely to change in the future._

With this tool you can fit your high-resolution models to measured SAXS data. Here we will cover all of the arguments and settings which are available for the fitting procedure. 
The program requires just two mandatory arguments: a path to an atomic model file, and the path to a SAXS data file:
`saxs_fitter <model file> <saxs file>`
## Output
By default all output will be saved in a new `output/saxs_fitter/<model-name>/` folder, although this location can be changed by specifying the `--output` argument (note that the subfolder `<model-name>` will always be created). 
In this folder you will find three files: 
- **\<model-name\>.scat**: A copy of the original SAXS data file, potentially truncated and scaled to different units. 
- **ausaxs.fit**: A data file containing the fitted curve evaluated at the same `q`-values as the input SAXS data file. 
- **report.txt**: A short report containing the most important information from the fit. Here you will find: 
	- *Fevals*: The number of function evaluations.
	- *chi2*: The absolute goodness-of-fit $\chi^2$ value. 
	- *dof*: The number of degrees of freedom. Say N is the number of data points in the input SAXS file. Then this will be equal to N - P, where P is the number of fit parameters. 
	- *chi2/dof*: The reduced $\chi^2$ value, $\chi^2_r$. This is what is generally reported by other fitting programs. 
	- *fitted parameters*: You will also find a list of the fit parameters showing their optimal values & associated uncertainties. Not all fitting routines support uncertainties, so depending on the settings this may be set to 0.  

Running the `plot.py` python script in this folder will generate two figures: 
- **log.png**: This top panel of this figure shows the fit plotted on top of the input data set, with the $\chi^2_r$ shown in the legend. The bottom panel shows the residual associated with each point, which ideally should have a Gaussian distribution with a mean of 0. 
- **loglog.png**: This shows the same plots as *log.png*, except with double-logarithmic axes. 

## Arguments
Arguments are handled by [CLI11](https://github.com/CLIUtils/CLI11). You can see a list of available arguments by providing the `--help` argument. 
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-h`, `--help`      | Help                       | Print a help message |
|`-s`, `--settings`  | Set settings file          | Set a settings file. This file can be used to easily set new default values for most arguments. |
|`-o`, `--output`    | Set output directory       | Set the path to the output directory |
|`-t`, `--threads`   | Set the number of threads  | Use this to limit the number of threads. By default all but one thread available on the system will be used. |
|`--quiet`           | Disbale optional information | No optional progress information will be printed to the console. |
|`--qmin`           | Set minimum q              | q-points in scattering data less than this value will be ignored. |
|`--qmax`           | Set maximum q              | q-points in scattering data larger than this value will be ignored. |
|`--fit-excluded-volume` | Enable excluded volume fitting | The scattering contribution of the excluded volume will be fitted. |
|`--hm` | Select a histogram manager | Select a different total scattering calculator. See below for more information. |
|`--no-exit-on-unknown-atom` | Do not exit when an unknown atom is encountered | Usually the program terminates if an unknown atom is found, since the charge cannot be correctly determined. If you would like to proceed anyway, supply this argument. |
|`--no-implicit-hydrogens` | Do not account for implicit hydrogens | By default structural information on all compounds are automatically downloaded from the RCSB database and used to select the correct form factor for each atom despite a lack of explicit hydrogens. Use this argument to disable this feature. |

### Histogram manager
The histogram manager is responsible for both calculating and Fourier transforming the distance histograms. There are multiple options available for this setting.

* `hmmt`: The default value is the HistogramManagerMultiThreaded (hmmt), which utilizes multiple threads to evaluate the distance histogram. This histogram is decomposed into a atomic and solvent partial histograms to allow for scaling the latter with a fitting parameter. The excluded volume is implicitly included by subtracting the total charge of the displaced solvent from the atoms. 

* `hmmtffx`: This is shorthand for explicit form factors, meaning that the atomic histogram from before is now further decomposed into contributions from individual atomic pairs. The excluded volume is represented by dummy atoms occupying the same positions as the real atoms. This allows us to later scale the excluded volumes of the structure with a fitting parameter. Note that this approach is equivalent to that of CRYSOL. 

* `hmmtffgs`: This is shorthand for a grid-based excluded volume, with a separate surface. Instead of occupying the atomic positions, the excluded volume is now represented by a grid superposed onto the structure. Every atom is then expanded as a sphere with a radius equal to their van der Waals radii, thus occupying all nearby grid cells. All occupied cells are then converted to excluded volume dummy atoms, split into an interior and exterior part. The exterior part can then be scaled with a fitting parameter, while the interior is untouched. As in the CRYSOL method, the atomic contribution is split into individual atomic pairs. 

> [!TIP]
> To mimic the CRYSOL method, use `saxs_fitter <model file> <saxs file> --hm hmmtffx --fit-excluded-volume`

### Settings file
The settings file is a handy tool for setting new default values. All arguments (and even some additional options) can be set in this file, and then automatically be used in future runs. By default the directory containing the atomic model file is scanned for a `settings.txt` file, which will be parsed and used if found. 

The most useful options beyond the arguments from the argument list are:
|  Name  | Description |
|--------|-------------|
| `skip` | Skip the first N entries in the SAXS data file. |
| `format` | Set the format of the outputted figures. |

### q-range
The two arguments `--qmin` and `--qmax` specifies the range of q-values used for the fit. Any data points outside this range in the scattering files will be discarded. 

