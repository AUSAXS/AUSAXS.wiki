With this tool you can fit your high-resolution models to measured SAXS data. Here we will cover all of the arguments and settings which are available for the fitting procedure. 

The most basic invocation of the program requires just two mandatory arguments: a path to an atomic model file, and the path to a SAXS data file:
`saxs_fitter <model file> <saxs file>`

## Output
By default all output will be saved in a new `output/saxs_fitter/<model-name>/` folder, although this location can be changed by specifying the `--output` argument (note that the subfolder `<model-name>` will always be created). 
In this folder you will find three files: 
- **ausaxs.fit**: A data file containing both the data and the fitted curve evaluated at the same `q`-values as the input SAXS data file. Note that the data may be truncated and scaled to inverse Angstroms, depending on your settings.  
- **report.txt**: A short report containing the most important information from the fit. Here you will find: 
	- *Fevals*: The number of function evaluations.
	- *chi2*: The absolute goodness-of-fit $\chi^2$ value. 
	- *dof*: The number of degrees of freedom. Say N is the number of data points in the input SAXS file. Then this will be equal to N - P, where P is the number of fit parameters. 
	- *chi2/dof*: The reduced $\chi^2$ value, $\chi^2_r$. This is what is generally reported by other fitting programs. 
	- *fitted parameters*: You will also find a list of the fit parameters showing their optimal values & associated uncertainties. Currently, the uncertainties are usually set to zero due to a lack of support from the optimization algorithms.  

Running the `plot.py` python script in this folder will generate two figures: 
- **log.png**: This top panel of this figure shows the fit plotted on top of the input data set, with the $\chi^2_r$ shown in the legend. The bottom panel shows the residual associated with each point, which ideally should have a Gaussian distribution with a mean of 0. 
- **loglog.png**: This shows the same plots as *log.png*, except with double-logarithmic axes. 

See e.g. the [plotting documentation](https://github.com/AUSAXS/AUSAXS/wiki/Plotting-scripts) for more information on this step. 

## Arguments
Arguments are handled by [CLI11](https://github.com/CLIUtils/CLI11). You can see a list of available arguments by providing the `--help` argument.  

### Argument groups
To avoid flooding the terminal with information on the many arguments the program supports, we have separated most of them into `argument groups` (`subcommands`), which are all listed at the bottom of the `help` output. To get more information on the arguments contained within each, simply invoke `--help` again along with the name of a group, e.g. `saxs_fitter --help <group>`. 

To set an argument from one of these groups, simply write the group name followed by the argument. Note that consecutive arguments from a given group can be given without repeating the name. 

As an example, `saxs_fitter <data> <pdb> exv --model grid --fit solv --keep data --qmax 1` sets the `model` argument and `fit` flag from the `exv` group, the `keep` flag from the `solv` group, and sets the `qmax` argument from the `data` group. 

### Base group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-h`, `--help`      | Help                       | Print a help message |
|`--licence`         | Print the licence          | Print the licence    |
|`-v`, `--version`   | See the program version    | See the program version. | 
|`-o`, `--output`    | Set output directory       | Set the path to the output directory |
|`-s`, `--settings`  | Set settings file          | Set a settings file. This file can be used to easily set new default values for most arguments. |
|`--ignore-unknown-atom` | Do not exit when an unknown atom is encountered | Usually the program terminates if an unknown atom is found, since the charge cannot be correctly determined. If you would like to proceed anyway, supply this argument. |
|`-t`, `--threads`   | Set the number of threads  | Use this to limit the number of threads. By default all but one thread available on the system will be used. |

### `data` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--qmin`           | Set minimum q              | q-points in scattering data less than this value will be ignored. |
|`--qmax`           | Set maximum q              | q-points in scattering data larger than this value will be ignored. |
|`-u`, `--unit`     | Set the data unit          | Set the unit of the scattering data. This is assumed to be inverse Angstroms by default. |
|`--skip`           | Skip `N` first data points | The first `N` points in the scattering data will be skipped. |

### `molecule` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--no-center`       | Do not center the structure | Usually the atomic structure is centered on origo. Pass this argument if you do not want this to happen. Note that this can cause issues with the grid-based solvation and excluded volume models. |
|`--use-occupancy`   | Use occupancy information  | The occupancy field in the `PDB` file will be used to scale the scattering contribution of each atom. |

### `exv` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-m`, `--model`     | Set excluded volume model  | Change the excluded volume model. More information on these can be found at the end of this table. |
|`--fit`             | Fit excluded volume        | Enable excluded volume fitting. This will add an additional fitting parameter for most excluded volume models. |
|`--fit-density`     | Fit solvent density        | Enable excluded solvent density fitting. This will always add an additional fitting parameter. |
|`--table`           | Set excluded volume table  | Change the excluded volume table backing the model. This will only affect the `fraser` model. |
|`-w`, `--width`     | Set grid width             | Change the grid width for the `grid` model. Note that this can be set independently of the `grid --width` argument, though this must always be an integer multiple of that one. |
|`--save`            | Save excluded volume       | Save the excluded volume as a `PDB` file. This will only work with the `grid` model. |

### `solv` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-m`, `--model`           | Set solvation shell model  | Change the model used to generate the hydration shell. Currently this should not be changed |
|`--`           | Set excluded volume model  | Change the excluded volume model. More information on these can be found at the end of this table. |


### `hydrogens` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--no-implicit-hydrogens` | Do not account for implicit hydrogens | By default structural information on all compounds are automatically downloaded from the RCSB database and used to select the correct form factor for each atom despite a lack of explicit hydrogens. Use this argument to disable this feature. |

### `grid` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|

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

