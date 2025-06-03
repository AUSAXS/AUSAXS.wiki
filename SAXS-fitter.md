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

## Graphical user interface

We have developed a custom GUI using [elements](https://github.com/cycfi/elements) supporting the most common options. If you prefer to use a visual interface, simply download and run the executable from the latest [release](https://github.com/klytje/AUSAXS/releases). If you do use this, you can skip over the next section on the command-line arguments.

> [!NOTE]
> Not all options are available through this interface.

## Arguments
Arguments are handled by [CLI11](https://github.com/CLIUtils/CLI11). You can see a list of available arguments by providing the `--help` argument.  

> [!WARNING]
> Arguments must be provided in a quite atypical fashion through argument _groups_! Make sure to carefully read the following section to understand how this works.

### Argument groups
To avoid flooding the terminal with information on the many arguments the program supports, we have separated most of them into argument _groups_ (subcommands), which are all listed at the bottom of the `help` output. To get more information on the arguments contained within each, simply invoke `--help` again along with the name of a group, e.g. `saxs_fitter --help <group>`. 

To set an argument from one of these groups, simply write the group name followed by the argument. Note that consecutive arguments from a given group can be given without repeating the group name. 

As an example, `saxs_fitter <data> <pdb> exv --model grid --fit solv --keep data --qmax 1` sets the `model` argument and `fit` flag from the `exv` group, the `keep` flag from the `solv` group, and sets the `qmax` argument from the `data` group. 

### Base group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-h`, `--help`      | Help                       | Print a help message |
|`--licence`         | Print the licence          | Print the licence    |
|`-v`, `--version`   | See the program version    | See the program version. | 
|`-o`, `--output`    | Set output directory       | Set the path to the output directory |
|`-s`, `--settings`  | Set settings file          | Set a settings file. This file can be used to easily set new default values for most arguments. |
|`--ignore-unknown-atom` | Do not exit when an unknown atom is encountered | Usually the program terminates if an unknown atom is found since its charge cannot be correctly determined. If you would like to proceed anyway, supply this argument. |
|`-t`, `--threads`   | Set the number of threads  | Use this to limit the number of processor threads. By default all but one thread available on the system will be used. |

### `data` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--qmin`           | Set minimum q              | q-points in scattering data less than this value will be ignored. |
|`--qmax`           | Set maximum q              | q-points in scattering data larger than this value will be ignored. |
|`-u`, `--unit`     | Set the data unit          | Set the unit of the scattering data. By default an educated guess will be made. |
|`--skip`           | Skip `N` first data points | The first `N` points in the scattering data will be skipped. |
|`--rebin`          | Rebin the data             | Rebin the data to improve the information content of each data point. |

### `molecule` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--no-center`       | Do not center the structure | Usually the atomic structure is centered on origo. Pass this argument if you do not want this to happen for whatever reason. Note that this may cause issues with the grid-based solvation and excluded volume models. |
|`--use-occupancy`   | Use occupancy information  | The occupancy field in the `PDB` file will be used to scale the scattering contribution of each atom. |

### `exv` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-m`, `--model`     | Set excluded volume model  | Change the excluded volume model. More information on these can be found at the end of this table. |
|`--fit`             | Fit excluded volume        | Enable excluded volume fitting. This will add an additional fitting parameter for most excluded volume models. |
|`--fit-density`     | Fit solvent density        | Enable excluded solvent density fitting. This will always add an additional fitting parameter. |
|`--table`           | Set excluded volume table  | Change the excluded volume table backing the model. This will only affect the `fraser` model. |
|`-w`, `--width`     | Set grid width             | Change the grid width for the `grid` model. Note that this can be set independently of the `grid --width` argument, though this must always be an integer multiple of that one. |
|`--save`            | Save excluded volume       | Save the excluded volume as a `PDB` file. This will only happen when using the `grid` model. |

The excluded volume model is responsible for both calculating and Fourier transforming the distance histograms. There are multiple options available for this setting.

* `simple`: The default 'simple' model, which treats all atoms as being completely equivalent. This is usually a good approximation for performing quick fits. 

* `fraser`: The Gaussian sphere-based model, as proposed by [Fraser _et al._](https://doi.org/10.1107/S0021889878014296) and first implemented in `CRYSOL`. This model uses both explicit atomic and excluded volume form factors, with the latter occupying the same positions as the real atoms. Note that this approach is equivalent to that of `CRYSOL`, `Pepsi-SAXS`, and `FoXS`. 

* `grid`: The grid-based model, where the excluded volume is modeled as a continuous grid. This also uses explicit atomic form factors, though the grid cells share a single excluded volume form factor.  

For more information regarding how each method is fitted, see the main `AUSAXS` article. 

<details>
<summary>Additional models</summary>

Note that these models are not as well-tested as those listed above, and are only listed for completeness. 

* `grid-base`: An alternative grid-based model, where the excluded volume fitting simply rescales the base excluded volume curve.  

* `grid-scalable`: Another grid-based model, where the excluded volume fitting is done by "stretching" the grid. A scaling factor is therefore multiplied onto all distances between dummy exv atoms. Note that this is very slow compared to the other grid methods.  

* `average`: This is an extension of the `simple` model, which uses individual form factors for the atomic species.  

* `crysol`, `foxs`, `pepsi`: These excluded volume models implements the excluded volume as defined in their respective papers. Note that none of them exactly reproduces the output from their respective programs.  
</details>

### `solv` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`-m`, `--model`     | Set hydration shell model  | Change the model used to generate the hydration shell. Currently this should not be changed |
|`--keep`            | Keep hydration molecules   | Keep the hydration molecules present in the structure file. Note that this will cause no further hydration molecules to be generated. |
|`--no-fit`          | Disable shell fitting      | Do not fit the scattering power of the hydration shell. Note that this should currently always be enabled, as the default and currently only available hydration model requires it. |

### `hydrogens` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--keep`            | Keep explicit hydrogens    | Keep the explicit hydrogens present in the structure file instead of accounting for them implicitly. This will also switch the excluded volume tables to a version containing non-zero hydrogen volumes. | 

### `grid` group
| Argument           | Name                       | Description |
|--------------------|----------------------------|-------------|
|`--rvol`            | Set min exv radius         | The volume occupied by each atom is calculated as `max(rvdw, rvol)`. This setting modifies the latter, allowing for generating either small and structured or large and homogeneous excluded volumes. |
|`-w`, `--width`     | Set the grid width         | Set the grid cell width. This will have a major impact on everything relying on the grid, including the hydration model, the volume calculations, and the grid-based excluded volume. | 