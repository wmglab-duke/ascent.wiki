- [1.1 ModelWrapper.addMaterialDefinitions()](https://github.com/wmglab-duke/ascent/wiki/S27:-Defining-and-assigning-materials-in-COMSOL#11-modelwrapperaddmaterialdefinitions)
- [1.2 Part.defineMaterial()](https://github.com/wmglab-duke/ascent/wiki/S27:-Defining-and-assigning-materials-in-COMSOL#12-partdefinematerial)
- [1.3 ModelWrapper.addCuffPartMaterialAssignment()](https://github.com/wmglab-duke/ascent/wiki/S27:-Defining-and-assigning-materials-in-COMSOL#13-modelwrapperaddcuffpartmaterialassignment)
- [1.4 ModelWrapper.addCuffPartMaterialAssignments()](https://github.com/wmglab-duke/ascent/wiki/S27:-Defining-and-assigning-materials-in-COMSOL#14-modelwrapperaddcuffpartmaterialassignments)
- [1.5 Adding and assigning default material properties](https://github.com/wmglab-duke/ascent/wiki/S27:-Defining-and-assigning-materials-in-COMSOL#15-adding-and-assigning-default-material-properties)

Materials are defined in the COMSOL “Materials” node for each material
“function” indicated in the “preset” cuff configuration file (i.e.,
cuff “insulator”, contact “conductor”, contact “recess”, and cuff
“fill”) and nerve domain (i.e., endoneurium, perineurium,
epineurium). Material properties for each function are assigned in
***Model*’s** “conductivities” JSON Object by either referencing
materials in the default materials library
(`config/system/materials.json`) by name, or with explicit definitions
of a materials name and conductivity as a JSON Object ([S8 Text](Link to S8)).

### 1.1 ModelWrapper.addMaterialDefinitions()

The user is unlikely to interface directly with the
`addMaterialDefinitions()` method in Java as it operates behind the
scenes. The method takes an input of a list of strings containing the
material functions (i.e., endoneurium, perineurium, epineurium, cuff
“fill”, cuff “insulator”, contact “conductor”, and contact “recess”),
***Model***, and a COMSOL `ModelParamGroup` for containing the material
properties as a COMSOL “Parameters Group” under COMSOL’s “Global
Definitions”. The method then loops over all material functions, creates
a new material if it does not yet exist as `“mat<#>”` using Part’s
`defineMaterial()` method, and adds the identifier (e.g., “mat1”) to the
`IdentifierManager`.

### 1.2 Part.defineMaterial()

The user is unlikely to interface directly with the `defineMaterial()`
method in Java as it operates behind the scenes to add a new material to
the COMSOL “Materials” node under “Global Definitions”. The method takes
inputs of the material’s identifier in COMSOL (e.g., “mat1”), function
(e.g., cuff “fill”), ***Model***, a library of predefined materials
(e.g., `materials.json`), a ModelWrapper instance, and the COMSOL
ModelParamGroup for material conductivities. The `defineMaterial()` method
uses materials present in ***Model’s*** “conductivities” JSON Object to
assign to each material function in the COMSOL model (e.g., insulator,
conductor, fill, endoneurium, perineurium, epineurium, or medium). The
material value for a function key in ***Model*** is either a string for
a pre-defined material in `materials.json`, or a JSON Object (containing
unit, label, and value) for a custom material. Assigning material
conductivities to material functions in this manner enables control for
a user to reference a pre-defined material or explicitly link a custom
material to a COMSOL model. In either the case of a predefined material
in `materials.json` or custom material in ***Model***, if the material is
anisotropic, the material value is assigned a string “anisotropic” which
tells the program to look for independent `“sigma_x”`, `“sigma_y”`, and
`“sigma_z”` values in the material JSON Object.

### 1.3 ModelWrapper.addCuffPartMaterialAssignment()

The user is unlikely to interface directly with the
`addCuffPartMaterialAssignment()` method in Java as it operates behind the
scenes. The method loads in a cuff part primitive’s labels from its
IdentifierManager. The method loops over the list of material JSON
Objects in the “preset” cuff configuration file. For each material
function in the “preset” cuff configuration file, the method creates a
COMSOL Material Link to assign a previously defined selection in a cuff
part instance to a defined material.

### 1.4 ModelWrapper.addCuffPartMaterialAssignments()

The user is unlikely to interface directly with the
`addCuffMaterialAssignments()` method in Java as it operates behind the
scenes. The method loops through all part instances in the cuff
configuration file, which is linked to ***Model*** by a string of its
file name under the “preset” key, and calls the
`addCuffMaterialAssignment()` method for each part instance. As described
in `addCuffPartMaterialAssignment()` above, a material is connected to the
selection within the part primitive by its label. In COMSOL, material
links appear in the “Materials” node. COMSOL assigns the material links
in the order of the part instances defined in the “preset” cuff
configuration file, which is important since material links overwrite
previous domain assignments. For this reason, it is important to list
part instances in “preset” cuff files in a nested order (i.e., the
outermost domains first, knowing that domains nested in space within
them will overwrite earlier domain assignments).

### 1.5 Adding and assigning default material properties

Default material properties defined in `config/system/materials.json`
are listed in Table A. To accommodate automation of
frequency-dependent material properties (for a single frequency, i.e.,
sinusoid), parameters for material conductivity that are dependent on
the stimulation frequency are calculated in Runner’s
`compute_electrical_parameters()` method and saved to ***Model*** before
the handoff() method is called. Our pipeline supports calculation of the
frequency-dependent conductivity of the perineurium based on
measurements from the frog sciatic nerve ([57](https://github.com/wmglab-duke/ascent/wiki/References)) using the
`rho_weerasuriya()` method in the Python Waveform class. See Fig. 2 for
identification of tissue types in a compound nerve cross section (i.e.,
epineurium, perineurium, endoneurium).

Table A. Default material conductivities.

| **Material**  | **Conductivity**             | **References**         |
| ------------- | ---------------------------- | ---------------------- |
| silicone      | 10^-12 \[S/m\]               | ([24](https://github.com/wmglab-duke/ascent/wiki/References))                 |
| platinum      | 9.43 ⨉ 10^6 \[S/m\]          | ([25](https://github.com/wmglab-duke/ascent/wiki/References))                 |
| endoneurium   | {1/6, 1/6, 1/1.75} \[S/m\]   | ([26,27](https://github.com/wmglab-duke/ascent/wiki/References))       |
| epineurium    | 1/6.3 \[S/m\]                | ([10,28,59](https://github.com/wmglab-duke/ascent/wiki/References)) |
| muscle        | {0.086, 0.086, 0.35} \[S/m\] | ([29](https://github.com/wmglab-duke/ascent/wiki/References))             |
| fat           | 1/30 \[S/m\]                 | ([30](https://github.com/wmglab-duke/ascent/wiki/References))             |
| encapsulation | 1/6.3 \[S/m\]                | ([28](https://github.com/wmglab-duke/ascent/wiki/References))                 |
| saline        | 1.76 \[S/m\]                 | ([31](https://github.com/wmglab-duke/ascent/wiki/References))                 |
| perineurium   | 1/1149 \[S/m\]               | ([27,57](https://github.com/wmglab-duke/ascent/wiki/References))           |