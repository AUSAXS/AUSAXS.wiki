_**Notice**: This tool is still in active development._


This tool allows you to perform custom rigidbody optimizations on your structures. Here we cover all of the arguments and settings available for the procedure, and also how to create your custom configuration files. 

### Arguments
Only two arguments are required for the most basic usage: a path to an atomic model file, and the path to a SAXS data file:  
`saxs_fitter <model file> <saxs file>`

## Output
By default all output will be saved in a new `output/rigidbody/<model-name>/` folder, although this location can be changed by specifying the `--output` argument (note that the subfolder `<model-name>` will always be created). 

## Configuration files
Due to the modular nature of our optimization algorithm, you can specify your very own custom routine. This section covers the possible options for this feature. 

| Element            | Arguments                       | Description |
|--------------------|----------------------------|-------------|
|`loop` | `N` | The most basic element, the loop, loops over all following elements `N` times. Terminate the section using an `end` element. |
| `end` | | This element marks the end of a previously declared loop. 
| `load` | `path`, `splits`, `names` | Load a `.pdb` file into memory and prepare it for optimization. |
| `constrain` | `body1`, `body2`, `id1`, `id2`, `type` | Impose a new restraint on the structure. |
| `autoconstrain` | `strategy` | Generate automatic constraints on the structure. |
| `parameter` | `decay time`, `translate`, `rotate`, `strategy`, `decay strategy` | Specify how the transformation parameters should be generated. |
| `select` | `strategy` | Specify how to select the bodies to transform. | 
| `transform` | `strategy` | Specify how to perform the transform. | 
| `optimize` | | Optimize the structure once using the currently active strategies. |
| `every` | `N` | Perform the following elements for every `N` iterations. Terminate the section using an `end` element. 
| `save` | `path` | Save the current conformation at the specified location. If the extension is `.pdb`, a pdb file will be generated. If the extension is `.xyz`, the current conformation will be appended to the animation file. |
| `save_on_improve` | `path` | See the `save` element for details. The save is triggered when the `optimize` element discovers a better conformation. |