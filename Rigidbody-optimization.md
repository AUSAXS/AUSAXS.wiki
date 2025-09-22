_**Notice**: This tool is still in active development._

This tool allows you to perform custom rigidbody optimizations on your structures. Here we cover all of the arguments and settings available for the procedure, and also how to create your custom configuration files. 

# Arguments
Only two arguments are required for the most basic usage: a path to a high-resolution atomic structure file, and the path to a SAXS data file:  
`rigidbody_optimizer <structure file> <saxs file>`

## Output
By default all output will be saved in a new `output/rigidbody/<structure name>/` folder, although this location can be changed by specifying the `--output` argument (note that the subfolder `<structure name>` will always be created). 

## Configuration files
Due to the modular nature of our optimization algorithm, you can specify your very own custom routine. To use such a configuration file, simply pass the path to the configuration file in the invocation: `rigidbody_optimizer <configuration file>`.  

The rest of this section covers all options for this feature. 

| Element            | Arguments                       | Description |
|--------------------|----------------------------|-------------|
|[`loop`](#loop) | `N` | The most basic element, the loop, loops over all following elements `N` times. Terminate the section using an `end` element. |
| [`end`](#end) | | This element marks the end of a previously declared loop. 
| [`load`](#load) | `pdb`, `saxs`, `splits`, `names` | Load a `.pdb` and a `.dat` file into memory. |
| [`constrain`](#constrain) | `first`, `second`, `iatom1`, `iatom2`, `type` | Impose a new restraint on the structure. |
| [`autoconstrain`](autoconstrain) | `strategy` | Generate automatic constraints on the structure. |
| [`parameter`](#parameter) | `iterations`, `translate`, `rotate`, `strategy`, `decay_strategy` | Specify how the transformation parameters should be generated. |
| [`select`](#select) | `strategy` | Specify how to select the bodies to transform. | 
| [`transform`](#transform) | `strategy` | Specify how to perform the transform. | 
| [`optimize`](#optimize) | | Optimize the structure once using the currently active strategies. |
| [`every`](#every) | `N` | Perform the following elements for every `N` iterations. Terminate the section using an `end` element. 
| [`save`](#save) | `path` | Save the current conformation at the specified location. If the extension is `.pdb`, a pdb file will be generated. If the extension is `.xyz`, the current conformation will be appended to the animation file. |
| [`on_improvement`](#on_improvement) | | Perform the following elements when a better conformation is found. Terminate the section using an `end` element. |
| [`symmetry`](#symmetry) | `point group` | Declare a structural symmetry. |

---

### loop 
_`loop <N>`_  

Start a new section which will be run `N` times. Terminate the section using the `end` element. 

---

### end
_`end`_  

Mark the end of either a `loop` or `every` element.

---

### load
_`load <pdb> <saxs> <splits> <names>`_  

This element handles all external file imports and thus supports a few different modes.  
At least one `load` element must contain the `saxs` argument with the path to the SAXS measurement.

_Single file_: 
- If `pdb` is a single path and no `split` is given, the entire structure is loaded as a single body. 
- If `pdb` is a single path and `split = chain`, the structure is split into multiple bodies based on their chainID. 
- If `pdb` is a single path and `split` is a list of indices, the structure is split into multiple bodies at these indices. 

_Wildcards_: 
- If `pdb` is a single path containing the character `%`, it is interpreted as a wildcard. 
&emsp;_Example_: Say you want to load the three files `file01.pdb`, `file02.pdb`, and `file03.pdb`. Then you can use `load file%%.pdb` to load them all.

_Multiple files_: 
- If `pdb` is a list of paths, the `split` argument is ignored and each structure is loaded as a separate body. 

Bodies constructed using this element can be referred to using the default names `bx`, where `x` is a simple counter starting at `1`. Alternatively if the `names` argument is supplied, they can be referred to using those.  

> [!TIP]
> You can use relative paths starting from both the configuration file itself and from where the program is running. 

---

### constrain
_`constrain <first>, <second>, <iatom1>, <iatom2>, <type>`_  

Create a new constraint from body `first` to body `second`.  
- _If `iatom1` and `iatom2` are supplied:_ Create a constraint between the given carbon atoms.  
- _If `type = center_mass`:_ Create a constraint between the center-mass atoms of the two bodies.  
- _If `type = closest`:_ Create a constraint between the two closest atoms of the two bodies.  

Note that you can use the body names for the two arguments `first` and `second`. `iatom1` and `iatom2` must be integer numbers, which you can get from e.g. PyMOL. 

> [!NOTE]
> Remember you can always chain any number of elements to constrain your system just the way you want!

---

### autoconstrain
_`autoconstrain <strategy>`_  

Automatically create constraints between all bodies.  
_If `strategy = linear`:_ Create a constraint between each sequential body at their closest point.  
_If `strategy = volumetric`:_ Create a constraint between each pair of bodies which are in close proximity to each other.  

> [!TIP]
> This element is extremely useful for quickly generating constraints for simple systems. 

---

### parameter
_`parameter <iterations> <translate> <rotate> <strategy> <decay_strategy>`_  

Specify a new generator for the transformation parameters.  
* `iterations` argument determines the decay rate of the generator. The amplitudes of both the translatorial and rotational components will go to zero after this number of iterations.  
* `translate` argument determines the starting amplitude of the translatorial component in angstroms.  
* `rotate` argument determines the starting amplitude of the rotational component in radians.  
* `strategy` options: `rotate_only`, `translate_only`, `both`.  
* `decay_strategy` options: `linear`, `exponential`

> [!TIP]
> A good strategy is to start with big movements and then gradually decrease their amplitude. 

---

### select
_`select <strategy>`_  

Specify how to select the bodies to transform.  
Options for `strategy`:  
&emsp;`random_body`: Select a random body to transform.  
&emsp;`random_constraint`: Select a random constraint to transform from.  
&emsp;`sequential`: Select each body in sequential order.  

---

### transform
_`transform <strategy>`_  

Specify how to apply the transformation to the bodies.  
Options for `strategy`:  
&emsp;`rigid_transform`: All bodies connected to the chosen body will be transformed as well.  
&emsp;`single_transform`: Only the chosen body will be transformed. This is likely to violate other constraints on the chosen body with larger transformation paramters. 

> [!NOTE]
> Typically you want to combine the `single_transform` with smaller transformations, or limit it to only rotations. 

---

### optimize
_`optimize`_  

Perform a single optimization using the currently specified strategies. 

> [!NOTE]
> This is the main element of the entire script. Every time this element is activated, one optimization step is run. You essentially always want this inside a `loop` element. 

---

### every
_`every <N>`_  

Start a new section which will be run once for every `N` iterations.  
Remember to terminate the section with an `end` statement. 

> [!NOTE]
> This is useful for keeping track of the optimization progress without being overwhelmed. You can combine this with e.g. the `save` element to regularly see the optimization progress. 

---

### on_improvement
_`on_improvement`_

Start a new section which will run once every time a better conformation (lower chi2) is found.  
Remember to terminate the section with an `end` statement. 

> [!NOTE]
> This is primarily useful for saving a history of the optimization using `save` statements. 

### save
_`save <path>`_  

Save the current conformation.  
- _If the extension is `pdb`:_ Save the current structure in the `pdb` format.  
- _If the extension is `xyz`:_ Append the current structure to the specified file. This is an animation format which can be played in PyMOL.  

> [!NOTE]
> To avoid continually overwriting the same file, an automatic counter is appended to the filename for `pdb` files. 

### symmetry
_`symmetry <point group>`_

> [!WARNING]
> This is a highly experimental feature. Use at your own risk. 

Declare a point group symmetry for single-body structures. The symmetry parameters `location` and `orientation` are defined and may be optimized using the `symmetry_only` parameter strategy.  

Currently, the following groups have been implemented: `p2`, `p3`, `p4`. 

_Why should I declare symmetries instead of simply optimizing two copies of the same domain?_  
By declaring a symmetry with this element, you switch to a more efficient symmetry-aware distance calculator.  
You also restrain the system to have fewer optimizable parameters over the two-copy approach, further increasing efficiency. 

---

## Example configuration:
First you must specify the structure to transform through the `load` element. Afterwards you can impose constraints on the loaded structure, either through the manual `constrain` elements or the automatic `autoconstrain`.  

Next you can specify how your structure should be transformed. There are three parts that goes into such a specification:  
&emsp; 1. Generating the transformation parameters,  
&emsp; 2. Selecting which body to transform,  
&emsp; 3. Specifying _how_ the selected body should be transformed.  
These three parts are made available as the `transform`, `select`, and `transform` elements. 

Finally you should specify how many iterations you want through the `loop` element, with an enclosed `optimize_once` element. This will run the actual optimization. Optionally you can add some `save_on_improvement` and `save` elements to get an insight into the actual optimization process. 

A sample configuration file can be seen below. 
```
load {
	pdb data/your_structure.pdb
	saxs data/your_measurement.dat
	split 5 10 15 20
}
autoconstrain linear
constrain {
	first b1
	second b2
	type closest
}
save initial_state.pdb
save trajectory.xyz
parameter_strategy {
	iterations 100
	translate 5
	rotate 1
	strategy rotate_only
	decay_strategy linear
}
selection_strategy sequential
loop 100
	optimize_once
	on_improvement 
		save trajectory.xyz
	end
end

parameter_strategy {
	iterations 1000
	translate 5
	rotate 1
	strategy rotate_and_translate
	decay_strategy linear
}
loop 1000
	optimize_once
	on_improvement
		save trajectory.xyz
	end
end
save final_state.pdb
```