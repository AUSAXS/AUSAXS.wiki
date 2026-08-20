_**Notice**: This tool is still in active development._

This tool allows you to perform custom rigidbody optimizations on your structures. Here we cover all of the arguments and settings available for the procedure, and also how to create your custom configuration files. 

_**NEW**_: You can now use this tool via the new Python GUI. Simply run the following commands to start it!
```python
pip install pyausaxs[all]
ausaxs gui
```

# Arguments
Only two arguments are required for the most basic usage: a path to a high-resolution atomic structure file, and the path to a SAXS data file:  
`rigidbody_optimizer <structure file> <saxs file>`

## Output
By default all output will be saved in a new `output/rigidbody/<structure name>/` folder, although this location can be changed by specifying the `--output` argument (note that the subfolder `<structure name>` will always be created). 

## Configuration files
Due to the modular nature of our optimization algorithm, you can specify your very own custom routine. To use such a configuration file, simply pass the path to the configuration file in the invocation: `rigidbody_optimizer <configuration file>`.  

The rest of this section covers all options for this feature. 

### Scope elements
All elements in the following table opens a new scope (code block), and must be terminated by an explicit `end` statement. 
| Element            | Arguments                       | Description |
|--------------------|----------------------------|-------------|
|[`loop`](#loop) | `N` | Loops over elements in its scope `N` times. 
| [`every`](#every) | `N` | Run elements in its scope once for every `N` iterations. 
| [`on_improvement`](#on_improvement) | | Run elements in its scope if a better conformation was found. |
| [`optimize_once`](#optimize_once) | | Optimize the structure once using the currently specified options. Its scope contains the transformed structure. |
| [`end`](#end) | | This element marks the end of a scope. |

These are the basic building blocks of your script, and can be combined in any way you like. 
<details>
<summary>Example of scopes</summary>

```
loop 100
  optimize_once
    on_improvement
      # this will be printed on every improvement
      print "Iteration {iteration} accepted. New best chi2: {chi2_best}"
    end
  end
  every 5
    # save the current state every 5 iterations
    save trajectory.xyz
  end
  loop 10
    # this will run a total of 1000 times
  end
end
```
</details>

### Unscoped elements
The remaining elements do not open their own scope. 
| Element            | Arguments                       | Description |
|--------------------|----------------------------|-------------|
| [`load`](#load) | `pdb`, `saxs`, `split`, `names` | Load a `.pdb` and a `.dat` file into memory. |
| [`output`](#output) | `path`, `mode` | Set the folder all output is written to. |
| [`constrain`](#constrain) | `first`, `second`, `iatom1`, `iatom2`, `type`, `distance` | Impose a new restraint on the structure. |
| [`autoconstrain`](#autoconstrain) | `strategy` | Generate automatic constraints on the structure. |
| [`parameter`](#parameter) | `iterations`, `translate`, `rotate`, `sym_translate`, `sym_rotate`, `decay` | Specify how the transformation parameters should be generated. |
| [`select`](#select) | `strategy` | Specify how to select the bodies to transform. | 
| [`transform`](#transform) | `strategy` | Specify how to perform the transform. | 
| [`save`](#save) | `path` | Save various data from the current conformation.|
| [`rename`](#rename) | `body`, `name` | Rename a body. |
| [`merge`](#merge) | `body`, `other bodies` | Merge a number of bodies. |
| [`delete`](#delete) | `bodies` | Delete a number of bodies. |
| [`split`](#split) | `body`, `splits` | Split the body at the given residue ids. |
| [`symmetry`](#symmetry) | `body`, `symmetry type` | Declare a structural symmetry. |
| [`convert_to_symmetry`](#convert_to_symmetry) | `bodies`, `type`, `tolerance` | Decompose bodies into a symmetry. | 
| [`print`](#print) | `msg` | Print a message to the terminal. |
| [`log`](#log) | `message` | Log a message to the log file. |
| [`seed`](#seed) | `seed` | Set the seed for the random number generator. |
| [`update`](#update) | `structure` | Publish the current structure to the GUI preview. |
| [`copy_loop`](#copy_loop) | `name` | Copy and run a previously declared loop. |

Single-argument elements can be written as `<element> <argument>`, while multi-argument elements must be split over multiple lines; see the example at the end. 

The two forms cannot be combined; an element takes its arguments either inline or in a block, never both. Unrecognised argument names and wrong argument counts are both rejected, with the error listing what the element accepts.

---

### loop 
_`loop <name> <N>`_  

Open and loop over a new [scope](#Scope-elements) `N` times.

* `name` [`string`]: The name to reference this loop by later.  
* `N` [`int`]: The number of times the scope will be run. 

If `N` is not provided, the `iteration` number from the last `parameter` element will be used instead. 
Remember to terminate the scope with an `end` statement.  

---

### optimize_once
_`optimize_once`_  

Generate and apply a single transform using the current set of parameters. 
This will open a new [scope](#Scope-elements) containing the transformed structure. When the scope ends, the structure fitness is evaluated:
* $\chi^2$ is better than the current best: The transformed structure is kept, and will persist after the scope ends. 
* $\chi^2$ is worse: The transformed structure will be discarded when the scope ends. 

Remember to terminate the scope with an `end` statement. 
> [!NOTE]
> This is the main element of your script. Every time this element is activated, one optimization step is run. You essentially always want this inside a `loop` element. 

---

### every
_`every <N>`_  

Open a new [scope](#Scope-elements) which will run once every `N` iterations.  

* **`N`** [`int`]: The number of activations required before the contained scope is run. 

Remember to terminate the scope with an `end` statement. 

> [!NOTE]
> This is useful for keeping track of the optimization progress without being overwhelmed. You can combine this with e.g. the `save` element to regularly see the optimization progress. 

---

### on_improvement
_`on_improvement`_

Open a new [scope](#Scope-elements) which will only be run if a better conformation (lower chi2) was found this iteration. 
Remember to terminate the scope with an `end` statement. 

> [!NOTE]
> This is primarily useful for saving a history of the optimization using `save` statements. 

### end
_`end`_  

Mark the end of a [scope](#Scope-elements). 

---

### load
_`load <pdb> <saxs> <split> <names>`_  

* **`pdb`** [`string`]: Path to the structure file. 
* **`saxs`** [`string`]: Path to the SAXS data file. 
* `split` [`string`, `vector<int>`]: Declare how to split the structure file into bodies. 
* `names` [`string`, `vector<string>`]: Custom names for the loaded bodies. 

This element handles all external file imports and thus supports a few different modes.  
At least one `load` element must contain the `saxs` argument.

_Single file_: 
- If `pdb` is a single path and no `split` is given, the entire structure is loaded as a single body. 
- If `pdb` is a single path and `split = chain`, the structure is split into multiple bodies based on their chainID. 
- If `pdb` is a single path and `split` is a list of residue ids, the structure is split into multiple bodies at these ids. 

_Wildcards_: 
* If `pdb` is a single path containing the character `%`, it is interpreted as a wildcard.  
_Example_: Say you want to load the three files `file01.pdb`, `file02.pdb`, and `file03.pdb`. Then you can use `load file%%.pdb` to load them all.

_Multiple files_: 
* If `pdb` is a list of paths, the `split` argument is ignored and each structure is loaded as a separate body. 

Bodies are initialized with the default names `bx`, where `x` is a simple counter starting at `1`. Alternatively, if the `names` argument is supplied, they can be referred to using those.  

> [!TIP]
> Paths are resolved relative to where the program was launched, and then relative to the folder holding the configuration file. The latter lets a script reference files placed next to it no matter where it is run from.

---

### output
_`output <path> <mode>`_  

Set the folder all output is written to. 

* **`path`** [`string`]: The output folder. 
* `mode` [`string`]: How `path` is resolved.  
  i. `relative`: Relative to where the program was launched. This is the default.  
  ii. `relative_config`: Relative to the folder holding the configuration file. 
  iii. `absolute`: As an absolute path.
---

### constrain
_`constrain <first>, <second>, <iatom1>, <iatom2>, <type>, <distance>`_  

Create constraints between bodies. 
* **`first`** [`string`, `int`]: The index or name of the first body.
* **`second`** [`string`, `int`]: The index or name of the second body.
* **`type`** [`string`]: Declare the type of constraint. 
* `iatom1` [`int`]: The index of the first atom. 
* `iatom2` [`int`]: The index of the second atom. 
* `distance` [`float`]: The target distance. 

The following options are available for the`type`:
 1. `cm`: Constrain the center-of-mass distance of the two bodies.  
 2. `bond`: Constrain a carbon-carbon bond  
     i. If `iatom1` and `iatom2` are given: Constrain the given carbon atoms.  
     ii. If not: Constrain the two closest carbon atoms in the two bodies. 
 3. `distance`: Constrain atom `iatom1` and `iatom2` with length `distance`. 
 4. `attract`: Create a maximum `distance` constraint between the two bodies.
 5. `repel`: Create a minimum `distance` constraint between the two bodies.

`first` and `second`accept both body names and indices. `iatom1` and `iatom2` must be integer numbers, obtained from e.g. PyMOL or by inspecting the structure file.  

> [!NOTE]
> You can chain any number of constraint elements to constrain your system just the way you want!
---

### autoconstrain
_`autoconstrain <strategy>`_  

Automatically create constraints between all bodies.  
* **`strategy`** [`string`] sets the generation strategy.  
  i. `backbone`: Go through the endpoints of each pair of bodies. If the C-alpha atoms located at these endpoints are close, create a `bond` constraint between them.  

> [!TIP]
> This element is useful for quickly linking the backbone of a split single-chain structure.

---

### parameter
_`parameter <iterations> <translate> <rotate> <sym_translate> <sym_rotate> <decay>`_

Specify a parameter generator for the transformations.
* **`iterations`** [`int`]: set the decay rate of the generator.
* `translate` [`float`]: the amplitude of body translations, in Ångström.
* `rotate` [`float`]: the amplitude of body rotations, in radians.
* `sym_translate` [`float`]: the amplitude of symmetry translations, in Ångström.
* `sym_rotate` [`float`]: the amplitude of symmetry rotations, in radians.
* `decay` [`string`]: `linear`, `exponential`, `none`. Defaults to `linear`.

Each amplitude is an upper bound on the magnitude of that component's contribution to a single step, scaled down over the run by the `decay` strategy. The four components are independent, and can be toggled off by setting them to zero. 

* `translate` and `rotate` move the real bodies themselves.
* `sym_translate` and `sym_rotate` move the parameters of any [declared symmetries](#symmetry).

<details>
<summary>Which amplitudes should I set?</summary>

For a structure of independent bodies joined by constraints, use `translate` and `rotate`.

For a structure whose only freedom is a declared symmetry, use `sym_translate` and `sym_rotate` only. The symmetric copies are generated from the base body's _current_ position, so translating or rotating the base body moves the whole assembly rigidly and does not change the scattering — spending steps on it is pure waste.

For a structure with both (e.g. a symmetric assembly whose subunit has been [split](#split) into domains), set all four. Their relative sizes then express how much you trust each part of the starting model.
</details>

> [!TIP]
> A good strategy is to start with big transforms and perfect the structure at the end. Note that the amplitudes decay over the run, so an over-large starting amplitude is not fatal — it merely wastes the early iterations, during which nothing is accepted. If your run only starts improving halfway through, your amplitudes were too large.

> [!NOTE]
> All rotation amplitudes are angles in radians. `rotate 3` is thus a rotation of nearly 172°, not 3°.

---

### select
_`select <strategy>`_  

Specify how to select the bodies to transform.  
* **`strategy`** [`string`]: The chosen strategy.  
  i. `random_body`: Select a random body to transform.  
  ii. `random_constraint`: Select a random constraint to transform from.  
  iii. `sequential_body`: Select each body in sequential order.  
  iv. `sequential_constraint`: Select each constraint in sequential order.  
  v. `<body>`: Select the specific body or symmetry. 

---

### transform
_`transform <strategy>`_  

Specify how to apply the transformation to the bodies.  
* **`strategy`** [`string`]: The chosen strategy.  
  i. `rigid_transform`: All bodies connected to the chosen body will be transformed as well.  
  ii.`single_transform`: Only the chosen body will be transformed. This is likely to violate constraints on the transformed body with larger transformation amplitudes. 

> [!NOTE]
> Typically you want to combine the `single_transform` with smaller transformations, or limit it to only rotations. 

---

### save
_`save <path>`_  

Save the current conformation.  
* **`path`** [`string`]: The path to write to. The extension defines the saved data:  
  i. `*.pdb`: Save the current structure in the `pdb` format.  
  ii. `*.xyz`: Append the current structure to the specified file. This is an animation format which can be played in PyMOL.  
  iii. `*.fit`: Save the current scattering curve. 

You can use a wildcard `%` in the path name to avoid overwriting the same data file: `out_%.pdb` creates the file `out_1.pdb` on first activation, `out_2.pdb` on second activation, and so on.

---

### rename  
_`rename <body> <name>`_

* **`body`** [`string`]: The body to be renamed. 
* **`name`** [`string`]: The new name. 

Rename a given body. The new name can be used to refer to this body in other elements. 

---

### merge  
_`merge <body> <other bodies>`_

* **`body`** [`string`]: The primary body. 
* **`other bodies`** [`string`]: The bodies to be merged into the primary.

---

### delete  
_`delete <bodies>`_

* **`bodies`** [`string`]: The bodies to be deleted. 

---

### split  
_`split <body> <splits>`_

* **`body`** [`string`]: The body to be split. 
* **`splits`** [`int`]: The list of residue ids to perform the split at. 

Split the given body into a number of new bodies, separated at the given residue ids. 

---

### symmetry
_`symmetry <body> <symmetry group>`_

* **`symmetry group`** [`string`]: The symmetry group to instantiate. Options:  
  i. `p2`: Point group of order 2. Ideal for dimers.  
  ii. `c[2-12]`: Cyclic group of order [2-12].  
  iii. `tetrahedral`, `octahedral`, `icosahedral`: Various polyhedral symmetries.  
  iv. `d[2-12]`: Dihedral group of order [2-12]. 
  v. `dp[2-12]`: Planar dihedral group of order [2-12]. 
* `body` [`string`]: The body to attach the symmetry to.  

Declare a symmetry for a given body.

<details>
<summary>Why should I declare symmetries instead of simply optimizing two copies of the same domain?</summary>  
By declaring a symmetry with this element, you switch to a more efficient symmetry-aware distance calculator.  
You also restrain the system to have fewer optimizable parameters over the two-copy approach, further increasing efficiency. 
</details>

---

### convert_to_symmetry
_`convert_to_symmetry <bodies> <type>`_
* **`bodies`** [`string`]: The bodies to decompose. Options:  
  i. single body: The body will automatically be split into the required number of subunits.  
  ii. multiple bodies: The body range to decompose.  
* **`type`** [`string`]: The symmetry group to instantiate.  
* `tolerance`: The maximum RMSD value allowed for the conversion.  

Convert the bodies into the given symmetry. The result will be a single body with the requested symmetry that best resembles the original structure. If the agreement is lower than the tolerance, the element fails.  
The inline form `convert_to_symmetry <type>` applies to every loaded body.  

---

### print
_`print <message> <colour>`_

Print a message to the terminal. 

* **`message`** [`string`]: The message to be printed.
* `color` [`string`]: The color of the text. Most basic colors are available; see [this link](https://github.com/AUSAXS/AUSAXS/blob/7e46a070c1fe2c2a9f2afa59013120faa1243943/include/core/utility/ConsoleColor.h#L15) for a list. 

Several runtime parameters can be printed using special keywords:  
i. `{iteration}`: The current iteration number.  
ii. `{iterations_total}`: The total iteration number.  
iii. `{chi2}`: The current $\chi^2$ value.  
iv. `{chi2_penalty}`: The current penalty to the $\chi^2$.  
v. `{chi2_no_penalty}`: The current $\chi^2$ without penalties.  
vi. `{body_names}`: The currently available body names.  

<details>
<summary>Example</summary>

```
print {
	msg "{iteration}/{iterations_total}: Chi2 is {chi2}."
	color "red"
}
```

</details>

---

### log
_`log <message>`_

Write a message to the log. 

* **`message`** [`string`]: The message to log. 

The same substitutions available for [`print`](#print) may be used here as well. 

---

### seed
_`seed <seed>`_

Set the seed of the random number generator. 

* **`seed`** [`int`]: The seed. 

---

### update
_`update structure`_  

Publish the current conformation to the GUI live preview. 

* **`structure`** [`string`]: The only supported target. 

Place this inside the optimization loop to update the preview as the run progresses. It does nothing if no GUI is connected.

> [!NOTE]
> Rejected states are only available inside the [`optimize_once`](#optimize_once) [scope](#Scope-elements). Placing this element outside its scope will only update once a new state is accepted. 

---

### copy_loop
_`loop copy <name>`_

Copy a previously defined loop. This will run it exactly as it was defined, including all contents, the same number of times as the original. 
This does _not_ open a new [scope](#Scope-elements), and should _not_ be terminated by an `end` statement. 

---

## Example configuration:
First you must specify the structure to transform through the `load` element. Afterwards you can impose constraints on the loaded structure, either through the manual `constrain` elements or the automatic `autoconstrain`.  

Next you can specify how your structure should be transformed. There are three parts that goes into such a specification:  
&emsp; 1. Generating the transformation parameters,  
&emsp; 2. Selecting which body to transform,  
&emsp; 3. Specifying _how_ the selected body should be transformed.  
These three parts are made available as the `transform`, `select`, and `transform` elements. 

Finally you need a `loop` element with an enclosed `optimize_once` element to actually run the optimization. Optionally, you can add some `on_improvement` and`print` elements to get an insight into the optimization process. 

Some examples are given below. 
<details>
<summary>Single-chain structure optimization</summary>

```
output output/single_chain
load {
	pdb data/structure.pdb
	saxs data/measurement.dat
	split 7 99 199 292
}
autoconstrain backbone

save initial_state.pdb
save trajectory.xyz
parameter {
	iterations 1000
	translate 10
	rotate 0.5
}

print "Initial chi2: {chi2}"
loop
	optimize_once
		on_improvement 
			print {
				msg "{iteration}/{iterations_total}: Accepted with new chi2 {chi2}"
				colour green
			}
			save curve_%.fit
			save trajectory.xyz
		end
	end
end
save final_state.pdb
```
</details>


<details>
<summary>p2 symmetry</summary>

```
load {
	pdb data/monomer.pdb
	saxs data/dimer.dat
}
symmetry p2
constrain {
	body1 b1s1
	body2 b1
	type attract
	distance 30
}
output output/symmetry

save initial_state.pdb
save trajectory.xyz
parameter {
	iterations 1000
	sym_translate 20
	sym_rotate 1.5
}

loop
	optimize_once
		save full.xyz
		on_improvement 
			print {
				msg "{iteration}/{iterations_total}: Accepted with new chi2 {chi2_no_penalty}"
				colour green
			}
			save trajectory.xyz
		end
	end
end
save final_state.pdb
```
</details>