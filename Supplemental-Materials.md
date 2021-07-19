![Inline image](uploads/63f5796722486ef09de331fc0793457b/Picture1_ScienceAdvances.jpg)

advances.sciencemag.org/cgi/content/full/sciadv.abj1568/DC1

Supplementary Materials for

**ASCENT: A Pipeline for Sample-Specific Computational Modeling of
Electrical Stimulation of Peripheral Nerves**

> Eric D. Musselman, Jake E. Cariello, Warren M. Grill\*, Nicole A.
> Pelot\*

\*Corresponding authors. Email: <warren.grill@duke.edu>;
<nikki.pelot@duke.edu>

[[_TOC_]]

**This PDF file includes:**

> Supplementary Text
> 
> Figs. S1 to S22
> 
> Tables S1 to S7

Main text figures to cross-reference here.

Fig. 1

Fig. 2

Fig. 3

Fig. 4

Fig. 5

Fig. 6

# Supplementary Text

## Metadata Required to Model an *In Vivo* Experiment Using the ASCENT Pipeline

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

1.  Detailed specifications / dimensions of the stimulating cuff
    electrode.

2.  Transverse cross section of the nerve where the cuff is placed,
    stained to visualize the different tissue types (e.g., using
    Masson’s trichrome), with a scale bar. Different possible sources
    for defining the nerve sample morphology include:
    
    a.  For best specificity, the nerve would be sampled from the
        specific animal used in the experiment being modeled. In this
        case, two colors of tissue dye may be used on the ventral and
        medial aspects of the nerve to maintain orientation information.
    
    b.  Otherwise, a sample from another animal of the same species
        could be used at the correct nerve level.
    
    c.  If multiple samples from other animals are available, they could
        be used to generate a representative nerve model, knowing the
        range of morphological metrics across individuals using the
        scripts/mock\_morphology\_generator.py script.
    
    d.  Lastly, published data could be used.

3.  Orientation and rotation of the cuff on the nerve (e.g., cuff
    closure on the ventral side of the nerve).

4.  Fiber diameters
    
    a.  Distributions of fiber diameters may be obtained from
        literature; otherwise, detailed electromicroscopic studies are
        required.
    
    b.  The fiber diameters found in the target nerve that will be
        simulated in NEURON. All diameters or a subset of diameters may
        be of interest.
    
    c.  Each fiber diameter of interest can be simulated for each fiber
        location of interest, or specific fiber diameters can be
        simulated in specific locations.

5.  Approximate tissue or fluids surrounding the nerve and cuff (e.g.,
    muscle, fat, or saline).

6.  Stimulation waveforms, pulse widths, and other parameters of the
    electrical signal.

7.  If comparing to neural recordings: distance between the stimulation
    and recording cuffs.

8.  If comparing to functional recordings (e.g., EMG): distance from the
    stimulation cuff to the location where the nerve inserts into the
    muscle.

## Sim4Life Validation

**Note to Editor: include with paper**

We designed test simulations to verify ASCENT’s activation thresholds.
The verifications were performed by The Foundation for Research
Technologies in Society (IT’IS) with the
[Sim4Life](https://zmt.swiss/sim4life/) (<https://zmt.swiss/sim4life/>)
(Zurich, Switzerland) simulation platform. Running the following
simulations required modification of the Sim4Life solver to implement
the required electrical anisotropy of tissue conductivities and the
boundary condition to represent the thin layer approximation used to
model the perineurium.

### Monofascicular Rat Nerve Model

We validated activation thresholds for fibers seeded in a model of a rat
cervical vagus nerve instrumented with a bipolar cuff electrode (**Fig.
S1**, **Fig. S2**).

The conductivity values applied to the rat cervical FEM are provided in
**Table S1**, and the boundary conditions applied are provided in
**Table S2**.

We compared thresholds for 100 5.7 µm myelinated axons (MRG model)
seeded in the cross section of the nerve in response to a single 100 µs
duration monophasic rectangular pulse. The differences in thresholds
between ASCENT and IT’IS model implementations was \<4.2% for all
fibers, demonstrating strong agreement (**Fig. S3**).

### Multifascicular Dummy Nerve Model

We validated activation thresholds for fibers seeded in a
multifascicular dummy nerve instrumented with a bipolar cuff electrode
(**Fig. S4**, **Fig. S5**). The segmented histology was created using
our mock\_morphology\_generator.py script.

The conductivity values applied to multifascicular nerve sample finite
element model are provided in **Table S1**, and the boundary conditions
applied are provided in in **Table S2**.

We seeded a single 5.7 µm diameter fiber in the center of each fascicle.
Between the ASCENT and IT’IS implementations, there was less than a 3%
difference in threshold to a single 100 µs duration monophasic
rectangular pulse.

### Multifascicular Human Nerve Model

We validated activation thresholds for fibers seeded in a
multifascicular human cervical vagus nerve instrumented with a LivaNova
bipolar cuff electrode (**Fig. S6**, **Fig. S7**). The segmented
histology was created using Nikon NIS-Elements.

The conductivity values applied to the human cervical vagus nerve sample
finite element model are provided in **Table S1**, and the boundary
conditions applied are provided in **Table S2**.

We seeded 5.7 µm diameter fibers in each fascicle. Between the ASCENT
and IT’IS implementations, there was less than 2.5% difference to a
single 100 µs duration monophasic rectangular pulse.

## *Your First Run*

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

*How to run the ASCENT pipeline, after completing the initial setup.*

The user provides binary mask inputs for the nerve and saves ***Sample
(i.e., sample.json)***, ***Model(s) (i.e., model.json)***, and ***Sim(s)
(i.e., sim.json)*** JSON configurations in directories, relative to the
project path defined in config/system/env.json. The directory names must
use indices that are consistent with the indices of ***Sample***,
***Model(s)***, and ***Sim(s)*** defined in ***Run***.

1.  **Masks*:*** User populates input/\<NAME\>/ (e.g., “Rat1-1”, which
    must match “sample” parameter in ***Sample***) with binary masks of
    neural tissue boundaries using either:
    
    1.  Segmented histology, or
    
    2.  Running the mock\_morphology\_generator.py script
        
        1.  Copy mock\_sample.json from config/templates/ to
            config/user/mock\_samples/ as \<mock\_sample\_index\>.json
            and update file contents, including the “NAME” parameter
            used to construct the destination path for the output binary
            masks, which serve as inputs to the pipeline.
        
        2.  Call “python run mock\_morphology\_generator
            \<mock\_sample\_index\>”.
        
        3.  The program saves a copy of the user’s mock\_sample.json and
            binary masks in input/\<NAME\>/.

2.  ***For one Sample:*** User copies sample.json from config/templates/
    to samples/\<sample\_index\>/ as sample.json and edits its contents
    to define the processing of binary masks to generate the
    two-dimensional cross section geometry of the nerve in the FEM. In
    particular, change “sample” to match \<NAME\>, the
    “scale\_bar\_length” parameter for s.tif (i.e., length in microns
    of your scale bar, which is oriented horizontally), and
    “mask\_input” in ***Sample*** accordingly. You have now created
    the directory for your first sample: sample \#\<sample\_index\>.

3.  ***For each Model:*** User copies model.json from config/templates/
    to samples/\<sample\_index\>/models/\<model\_index\>/ as model.json
    and edits its contents to define the three dimensional FEM.
    
    1.  ***Preset:*** User defines a new “preset” cuff JSON file, which
        contains instructions for creating their cuff electrode, and
        saves it as config/system/cuffs/\<preset\_str\>.json.
    
    2.  The \<preset\_str\>.json file name must be assigned to the
        “preset” parameter in ***Model.***

4.  ***For each Sim:*** User copies sim.json from config/templates/ to
    config/user/sims/ as \<sim\_index\>.json and edits its contents to
    inform the NEURON simulations.

5.  ***Run:*** User copies run.json from config/templates/ to
    config/user/runs/ as \<run\_index\>.json and edits the indices for
    the created ***Sample***, ***Model(s)***, and ***Sim(s)***
    configurations.

6.  The pipeline is run from the project path (i.e., the path to the
    root of the ASCENT pipeline, which is defined in
    config/system/env.json) with the command “python run pipeline \<run
    indices\>”, where \<run indices\> is a list of space-separated
    ***Run*** indices (if multiple ***Sample*** indices, one ***Run***
    for each). The pipeline outputs ready-to-submit NEURON simulations
    and associated ***Run file(s)*** to the “ASCENT\_NSIM\_EXPORT\_PATH”
    directory as defined in config/system/env.json. NEURON simulations
    are run locally or submitted to a computer cluster with the command
    “python submit.py \<run indices\>” from the export directory.

### Task Given to Beta Testers

We sent the pipeline code, manuscript, and the following task to beta
testers (both within our lab at Duke and externally). Following this
task and verifying the threshold value is a suitable way to familiarize
yourself with the ASCENT code and documentation.

We provided segmented histology of a rat cervical vagus nerve
(examples/beta\_task/). Please simulate activation thresholds in
response to a charge balanced, biphasic pulse (PW1 = 100 μs, interphase
gap of 100 μs, PW2 = 400 μs) using Purdue’s bipolar cuff design.

  - MRG 8.7 μm diameter fibers

  - Fibers placed in nerve cross section using a 6 spoke wheel with 2
    fibers per spoke

  - Custom material for surrounding medium with isotropic conductivity
    1/20 \[S/m\]

After your thresholds have been computed, build a heatmap for the
threshold at each fiber location using the example script:
examples/analysis/heatmap\_monofasc.py.

Through this exercise, you will:

  - Place and name binary masks of the nerve morphology in the proper
    directories
    
      - Binary masks provided

  - Define and assign a custom material

  - Build and solve a finite element model

  - Define placement of fibers in the nerve cross section

  - Parameterize your custom stimulation waveform

  - Simulate activation thresholds for a specific fiber model by
    submitting NEURON simulations locally or to a computer cluster

  - View and analyze your data
    
      - Plot samples with color-coded fiber (x,y)-coordinates
    
      - Heatmap of fiber thresholds

For the following exercise, we ask that you please attempt to accomplish
the prescribed modeling tasks with the paper and associated supplemental
documentation as your primary reference.

Check: Threshold for inner0\_fiber0 (thresh\_inner0\_fiber0.dat) should
be -0.028732 mA

We provided ***Sample***, ***Model***, and ***Sim*** JSON files for the
solution in examples/beta\_task/.

## JSON File Parameter Guide

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Notes:

“//" is not valid JSON syntax; comments are not possible in JSON.
However, we sparingly used this notation in the JSON examples below to
provide context or more information about the associated line. Each
value following a key in the syntax denotes the *type* of the value, not
its literal value: “\[\<Type X\>, …\]” syntax indicates that the type is
an array of Type X. Occasionally, a single value may be substituted for
the list if only a single value is desired, but this functionality
differs between keys, so be sure to read the documentation before
attempting for any given key-value pair. If a parameter is optional, the
entire key-value can be omitted from the JSON file and the default value
will be used.

For calculated values, the user can either keep the key with a dummy
value or remove the key entirely when setting up JSON files for a
pipeline run.

JSON Object names, keys, and values (e.g., filename strings) are
case-sensitive.

The order of key-value pairs within a JSON Object does not matter.
Saving/loading the file to/from memory is likely to reorder the contents
of the file.

### run.json

1.  Named file: config/user/runs/\<run\_index\>.json

2.  Purpose: Instructs the pipeline on which input data and user-defined
    parameters to use in a single program “run”, where one “run”
    configuration serves a single ***Sample*** and a list of
    ***Model(s)*** and ***Sims(s)***. Enables operational control
    (breakpoints, which FEM files to save/discard). Keeps track of
    successful/failed FEMs in Java.

3.  Syntax: To declare this entity in config/user/runs/, use the
    following syntax:

{

"submission\_context": String,  
"sample": Integer, // note, only one value here\!  
"models": \[Integer, ...\], // pipeline will create all pairwise combos
of …  
"sims": \[Integer, ...\], // … models and sims  
"recycle\_meshes": Boolean,  
"break\_points": {  
  "pre\_java": Boolean, // before Runner’s handoff() method to
Java/COMSOL  
  "pre\_geom\_run": Boolean, // immediately before geometry operations  
  "post\_geom\_run": Boolean, // immediately after geometry operations  
  "pre\_mesh\_proximal": Boolean, // immediately before mesh prox
operations  
  "post\_mesh\_proximal": Boolean, // immediately post mesh prox
operations  
  "pre\_mesh\_distal": Boolean, // immediately before mesh dist
operations  
  "post\_mesh\_distal": Boolean, // immediately post mesh dist
operations  
  "post\_material\_assign": Boolean, // immediately post assigning
materials  
  "pre\_loop\_currents": Boolean // immediately before solving for
bases  
},  
"models\_exit\_status": \[Boolean, ...\], // one entry for each
***Model***

"keep": {

"debug\_geom": Boolean,

"mesh": Boolean,  
  "bases": Boolean  
},

"partial\_fem": {

"cuff\_only": Boolean,

"nerve\_only": Boolean

},

"local\_avail\_cpus": Integer  
}

4.  Properties

“submission\_context”: The value (String) of this property tells the
system how to submit the n\_sim NEURON jobs based on the computational
resources available. Value can be either “cluster” or “local”. Required.

“sample”: The value (Integer) of this property sets the sample
configuration index (“***Sample***”). Note that this is only ever one
value. To loop ***Samples***, create a ***Run*** for each. Required.

“models”: The value (\[Integer, ...\]) of this property sets the model
configuration indices (“***Model***”). Required.

“sims”:  The value (\[Integer, ...\]) of this property sets the
simulation configuration indices (“***Sim***”). Required.

“recycle\_meshes”: The value (Boolean) of this property instructs the
pipeline to search for mesh matches for recycling a previously generated
FEM mesh if set to true. If this property is not specified, the default
behavior of the pipeline is false, meaning that it will not search for
and recycle a mesh match (see ModelSearcher and
mesh\_dependent\_model.json). Optional.

“break\_points”: The value (Boolean) of each breakpoint results in the
program terminating or continuing with the next ***Model*** index. In
Runner, the program checks that at most one breakpoint is true and
throws an exception otherwise. The breakpoint locations enable the user
to run only up to certain steps of the pipeline, which can be
particularly useful for debugging. If a breakpoint is not defined, the
default behavior is false (i.e., the pipeline continues beyond the
breakpoint). Optional.

“models\_exit\_status”: The value (\[Boolean, ...\]) of this property
indicates if Java successfully made the FEMs for the corresponding model
indices (“models” property). The user does not need to include this
property before performing a run of the pipeline, as it is automatically
added in Java (COMSOL FEM processes) and is then used to inform Python
operations for making NEURON simulations. The value will contain one
value for each ***Model*** listed in “models”. If a ***Model*** fails,
the pipeline will skip it and proceed to the next one. Automatically
added.

“keep”: The value (Boolean) of each property results in the program
keeping or deleting large COMSOL \*.mph files for the “debug\_geom.mph”,
“mesh.mph” and bases/ for a given ***Model***. If a keep property is not
defined, the default behavior is true and the associated \*.mph file is
saved. If “mesh.mph” is saved, the file can later be used if another
***Model*** is a suitable “mesh match” and “recycle\_meshes” is true
(see ModelSearcher, mesh\_dependent\_model.json). If bases/ are saved, a
new ***Sim*** for a previously computed ***Sample*** and ***Model*** can
be probed along new fibersets/ to create potentials/*.* Optional.

“partial\_fem”: The value (Boolean) of each property results in the
program terminating after building the COMSOL FEM geometry for only the
cuff (“cuff\_only”) or only the nerve (“nerve\_only”). The program
terminates after the “debug\_geom.mph” file is created. If the
“partial\_fem” JSON Object is not included, the value of each Boolean
is treated as false, meaning that the “debug\_geom.mph” file will
contain the nerve and cuff electrode. An error is thrown if the user may
set both values for “cuff\_only” and “nerve\_only” to true. To build the
geometry of both the cuff and the nerve, but not proceed with meshing or
solving the FEM, the user should set the value for “post\_geom\_run”
under “break\_points” to true. Optional.

“local\_avail\_cpus”: The value (Integer) sets the number of CPUs that
the program will take if the “submission\_context” is “local”. We check
that the user is not asking for more than one less that the number of
CPUs of their machine, such that at least one CPU is left for the
machine to perform other processes. Optional, but if using submitting
locally, the program will take all CPUs except 1 if this value is not
defined.

5.  Example:

{

"submission\_context": “cluster”,

"sample": 62,

"models": \[0\],

"sims": \[99\],

"recycle\_meshes": true,

"break\_points": {  
  "pre\_java": false,  
  "pre\_geom\_run": false,  
  "post\_geom\_run": true,  
  "pre\_mesh\_proximal": false,  
  "post\_mesh\_proximal": false,  
  "pre\_mesh\_distal": false,  
  "post\_mesh\_distal": false,  
  "post\_material\_assign": false,    
  "pre\_loop\_currents": false  
},

"models\_exit\_status": \[true\],

"keep": {  
  "debug\_geom": true,  
  "mesh": true,

"bases": true  
},

"partial\_fem": {

"cuff\_only": false,

"nerve\_only": false

},

"local\_avail\_cpus": 3  
}

### sample.json

1.  Named file: samples/\<sample\_index\>/sample.json

2.  Purpose: Instructs the pipeline on which sample-specific input data
    and user-defined parameters to use for processing nerve sample
    morphology inputs in preparation for 3D representation of the sample
    in the FEM (***Sample***).

3.  Syntax: To declare this entity in
    samples/\<sample\_index\>/sample.json, use the following syntax:

{  
"sample": String,  
"sex": String,  
"level": String,  
"samples\_path": \[  
  String  
\],  
"scale": {  
  "scale\_bar\_length": Double,  
  "shrinkage": Double  
},  
"boundary\_separation": {  
  "fascicles": Double,  
  "nerve": Double  
},  
"modes": {  
  "mask\_input": String,  
  "nerve": String,  
  "deform": String,  
  "ci\_perineurium\_thickness": String,  
  "reshape\_nerve": String  
},

"morph\_count": Integer,

"deform\_ratio": Double,  
"Morphology": {  
  "Nerve": {  
      "Area": Double  
   },  
  "Fascicles": \[  
    {  
      "outer": {  
        "area": Double,  
        "x": Double,  
        "y": Double,  
        "a": Double,  
        "b": Double,  
        "angle": Double  
      },  
      "inners": \[  
        {  
          "area": Double,  
          "x": Double,  
          "y": Double,  
          "a": Double,  
          "b": Double,  
          "angle": Double  
        },  
        ...  
      \]  
    },  
    ...  
  \]  
}  
}

1.  Properties

“sample”: The value (String) of this property sets the sample
name/identifier (e.g., “Rat1-1”) to relate to bookkeeping for input
morphology files (Fig. 1). The value must match the directory name in
input/\<NAME\>/ that contains the input morphology files. Required.

“sex”: The value (String) of this property assigns the sex of the
sample. Optional, for user records only.

“level”: The value (String) of this property assigns the location of the
nerve sample (e.g., cervical, abdominal, pudendal). Optional, for user
records only.

“samples\_path”: The value (\[String, ...\]) is the path to the
directory containing input morphology files for all samples for a given
project. Required.

“scale”

  - “scale\_bar\_length”: The value (Double, units: micrometer) is the
    length of the scale bar in the binary image of the scale bar
    provided (s.tif, note that the scale bar must be oriented
    horizontally). Required.

<!-- end list -->

  - “shrinkage”: The value (Double) is the shrinkage correction for the
    nerve morphology binary images provided as a decimal (e.g., 0.20
    results in a 20% expansion of the nerve, and 0 results in no
    shrinkage correction of the nerve). Required, must be greater than
    0.

“boundary\_separation”

  - “fascicles”: The value (Double, units: micrometer) is the minimum
    distance required between boundaries of adjacent fascicles
    (post-deformation, see Deformable). Required for samples with
    multiple fascicles.
    
      - Note that this is a distinct parameter from
        “min\_fascicle\_separation” in mock\_sample.json, which
        controls the minimum distance between fascicles in the binary
        image mask inputs to the pipeline, which is later deformed to
        fit in the cuff electrode using Deformable.

  - “nerve”: The value (Double, units: micrometer) is the minimum
    distance required between the boundaries of a fascicle and the nerve
    (post-deformation, see Deformable). Required if “nerve” in
    ***Sample*** is “PRESENT”.

“modes”: 

  - “mask\_input”:  The value (String) is the “MaskInputMode” that tells
    the program which segmented histology images to expect as inputs for
    fascicles. Required.
    
      - As listed in Enums, modes include: 
        
        1.  “INNERS”: Program expects segmented images of only inner
            fascicle boundaries.
        
        2.  “INNER\_AND\_OUTER\_SEPARATE”: Program expects segmented
            image of inners in one file and segmented image of outers in
            another file.
        
        3.  “INNER\_AND\_OUTER\_COMPILED”: Program expects a single
            segmented image containing boundaries of both inners and
            outers.

  - “nerve”: The value (String) is the “NerveMode” that tells the
    program if there is an outer nerve boundary (epineurium) segmented
    image to incorporate into the model. Required.
    
      - As listed in Enums, known modes include:
        
        1.  > “PRESENT”: Program expects a segmented image for a nerve
            > (n.tif) to incorporate into the model. The value must be
            > PRESENT if multifascicular nerve, but can also be PRESENT
            > if monofascicular.
        
        2.  > “NOT\_PRESENT”: Program does not try to incorporate a
            > nerve boundary into the model. The value cannot be
            > NOT\_PRESENT if multifascicular nerve, but can be
            > NOT\_PRESENT if monofascicular.

  - “deform”: The value (String) is the “DeformationMode” that tells the
    program which method to use to deform the nerve within the cuff. If
    the “NerveMode” (i.e., “nerve” parameter) is defined as
    “NOT\_PRESENT” then the “DeformationMode” (i.e., “deform”
    parameter) must be “NONE”. Required.
    
      - As listed in Enums, known modes include:
        
        1.  > “NONE”: The program does not deform the nerve when it is
            > placed in the cuff electrode. In the pipeline’s current
            > implementation, this should be the value for all nerve
            > samples without epineurium (i.e., “NOT\_PRESENT” for
            > “nerve”).
        
        2.  > “PHYSICS”: The program uses a physics-based deformation of
            > the nerve to the final inner profile of the nerve cuff,
            > morphing from the original trace towards a circular trace.
            > In the pipeline’s current implementation, this is the
            > required “DeformationMode” for modeling compound nerve
            > samples. See “deform\_ratio” below; if deform\_ratio = 0,
            > then the original nerve trace is used and if deform\_ratio
            > = 1, then the nerve trace will be made circular.

  - “ci\_perineurium\_thickness”: The value (String) is the
    “PerineuriumThicknessMode” that tells the program which method to
    use to define perineurium thickness. Required.
    
      - As listed in Enums, known “PerineuriumThicknessModes” include:
    
    <!-- end list -->
    
      - “MEASURED”: The program determines the average thickness of the
        perineurium using the provided inner and outer boundaries (i.e.,
        “MaskInputMode”: INNER\_AND\_OUTER\_SEPARATE or
        INNER\_AND\_OUTER\_COMPILED). The thickness is determined by
        finding the half the difference in diameters of the circles with
        the same areas as the inner and outer traces of the fascicle.
    
      - Linear relationships between fascicle diameter and perineurium
        thickness as stored in config/system/ci\_peri\_thickness.json:
        
          - “GRINBERG\_2008”
        
          - “PIG\_VN\_INHOUSE\_200523”
        
          - “RAT\_VN\_INHOUSE\_200601”
        
          - “HUMAN\_VN\_INHOUSE\_200601”

<!-- end list -->

  - > “reshape\_nerve”: The value (String) is the “ReshapeNerveMode”
    > that tells the program which final nerve profile
    > (post-deformation) to use when “deform” is set to “PHYSICS”.
    > Required.
    
      - > As listed in Enums, known “ReshapeNerveModes” include:
        
          - > “CIRCLE”: The program creates a circular nerve boundary
            > with a preserved cross-sectional area.

“morph\_count”: The value (Integer) can be used to set the number of
intermediately deformed nerve traces between the boundary\_start and
boundary\_end in Deformable if the “DeformationMode” is “PHYSCIS”. An
excessively large number for morph\_count will slow down the deformation
process, though a number that is too small could result in fascicles
“escaping” from the nerve. Optional; if not specified default value is
36.

“deform\_ratio”: The value (Double, range: 0 to 1) can be used to deform
a nerve if “DeformationMode” is “PHYSICS” to an intermediately deformed
boundary\_end. For example, if the “ReshapeNerveMode” is “CIRCLE” and
deform\_ratio = 1, then the boundary\_end will be a circle. However, if
the “ReshapeNerveMode” is “CIRCLE” and deform\_ratio = 0, the
boundary\_end will be the original nerve trace. A value between 0 and 1
will result in a partially deformed nerve “on the way” to the final
circle nerve boundary. Optional, but default value is 1 if not defined
explicitly.

“Morphology”: This JSON Object is used to store information about the
area and best-fit ellipse information of the nerve and fascicles (outer
and inners). The user does not set values to these JSON structures, but
they are a convenient record of the nerve morphometry for assigning
model attributes based on the anatomy and data analysis. Units:
micrometer<sup>2</sup> (area); micrometer (length). User does NOT
manually set these values. Automatically populated.

1.  Example: 

{  
"sample": "Rat16-3", // monofascicular nerve without epineurium  
"sex": "M",  
"level": "Cervical",  
"samples\_path": \[  
  "samples"  
\],  
"scale": {  
  "scale\_bar\_length": 500,  
  "shrinkage": 0.2  
},  
"modes": {  
  "mask\_input": "INNER\_AND\_OUTER\_COMPILED",  
  "nerve": "NOT\_PRESENT",  
  "deform": "NONE",  
  "ci\_perineurium\_thickness": "MEASURED",  
  "reshape\_nerve": "NONE"

},  
"Morphology": {  
  "Nerve": null,  
  "Fascicles": \[     

{

       "outer": {

          "area": 3822.2482582148805,

           "x": 0.9345049858093262,

       "y": 0.547715425491333,

     "a": 53.227294921875,

     "b": 95.37359619140625,

     "angle": 12.440727233886719

         },

         "inners": \[

{

     "area": 3569.204913019861,

          "x": 1.0080997943878174,

       "y": 0.5349266529083252,

       "a": 51.09575653076172,

       "b": 93.090087890625,

       "angle": 12.47867107391357

}

         \]

    }

\]

}  
}

### mock\_sample.json

1.  Named file: config/user/\<mock\_sample\_index\>.json

2.  Purpose: Instructs the pipeline on which user-defined parameters to
    use for synthesizing nerve sample morphology inputs (i.e., 2D binary
    images of segmented nerve morphology) for a single sample in
    preparation for 3D representation of the nerve in the FEM.

3.  Notes:

Eccentricity (e) is defined as a function of the major (a-) and minor
(b-) axes as follows:

\[e = \ \sqrt{1 - \frac{b^{2}}{a^{2}}}\]

4.  Syntax: To declare this entity in 
    config/user/\<mock\_sample\_index\>.json, use the following syntax:

{

"global": {

    "NAME": String

  },

  "scalebar\_length": Double,

  "nerve": {

    "a\_nerve": Double,

    "b\_nerve": Double,

    "rot\_nerve": Double

  },

  "figure": {

    "fig\_margin": Double,

    "fig\_dpi": Integer

  },

// EXAMPLE POPULATE Parameters for EXPLICIT

"populate": {

  "mode": "EXPLICIT",

  "min\_fascicle\_separation": 5,

  "Fascicles": \[

    {

      "centroid\_x": Double,

      "centroid\_y": Double,

      "a": Double,

      "b": Double,

      "rot": Double

    },

    ...

   \]

},

// EXAMPLE POPULATE Parameters for TRUNCNORM

  "populate": {

    "mode": "TRUNCNORM",

    "mu\_fasc\_diam": Double,

    "std\_fasc\_diam": Double,

    "n\_std\_diam\_limit": Double,

    "num\_fascicle\_attempt": Integer,

    "num\_fascicle\_placed": Integer,

    "mu\_fasc\_ecc": Double,

    "std\_fasc\_ecc": Double,

    "n\_std\_ecc\_limit": Double,

    "max\_attempt\_iter": Integer,

    "min\_fascicle\_separation": Double,

    "seed": Integer

  },

  // EXAMPLE POPULATE Parameters for UNIFORM

  "populate": {

    "mode": "UNIFORM",

    "lower\_fasc\_diam": Double,

    "upper\_fasc\_diam": Double,

    "num\_fascicle\_attempt": Integer,

    "num\_fascicle\_placed": Integer,

    "lower\_fasc\_ecc": Double,

    "upper\_fasc\_ecc": Double,

    "max\_attempt\_iter": Integer,

    "min\_fascicle\_separation": Double,

    "seed": Integer

  }

}

  - Properties:

“global”: The global JSON Object contains key-value pairs to document
characteristics of the sample being synthesized. Required.

  - “NAME”: The value (String) of this property sets the sample
    name/identifier (e.g., Pig1-1) to relate to bookkeeping. The value
    will match the directory name in input/ containing the synthesized
    morphology files created by the mock\_morphology\_generator.py.
    Required.

“scalebar\_length”: The value (Double, units: micrometer) is the desired
length of the scale bar in the generated binary image of the scale bar
(s.tif). Required.

“nerve”: The nerve JSON Object contains key-value pairs for the
elliptical nerve’s size and rotation. Required.

  - “a\_nerve”: Value is the nerve ellipse axis ‘a’ (Double, units:
    micrometer). Required.

  - “b\_nerve”: Value is the nerve ellipse axis ‘b’ (Double, units:
    micrometer). Required.

  - “rot\_nerve”: Value is the nerve ellipse axis rotation (Double,
    units: degrees). Positive angles are counter-clockwise and negative
    are clockwise, relative to orientation with a-axis aligned with
    +x-direction. Required.

“figure”: The figure JSON Object contains key-value pairs for parameters
that determine the size and resolution of the generated binary masks.
Required.

  - “fig\_margin”: The value (Double, \>1 otherwise an error is thrown)
    sets the x- and y-limits of the binary masks generated. The limits
    are set relative to the maximum nerve ellipse axis dimension (+/-
    fig\_margin\*max(a\_nerve, b\_nerve) in both x- and y-directions).
    Required.

  - “fig\_dpi”: The value (Integer) is the “dots per inch” resolution of
    the synthesized binary images. Higher resolutions will result in
    more accurate interpolation curves of inners in COMSOL. We recommend
    \>1000 for this value. Required.

“populate”: The populate JSON Object contains key-value pairs for
parameters that determine how the nerve contents (i.e., fascicle inners)
are populated. Required.

  - “mode”: The value (String) is the “PopulateMode” that tells the
    program which method to use to populate the nerve. Required.
    
      - As listed in Enums, known “PopulateModes” include: 
        
          - “EXPLICIT”: Populates the nerve with elliptical inners that
            are defined explicitly by the user.
            
              - “min\_fascicle\_separation”: The value (Double, units:
                micrometer) determines the minimum distance between
                fascicle boundaries in the binary mask image that the
                pipeline will allow without throwing an error. This
                value controls the separation required between fascicles
                in the binary mask only. There is a separate parameter
                for forcing a distance (post-deformation) of the nerve
                between fascicles and between fascicles and the nerve
                boundary in sample.json. Required.
            
              - “Fascicles”: The value List\[JSON Object\] contains a
                JSON Object for each inner. Required. Within each JSON
                Object, the following key-value pairs are present:
                
                  - “centroid\_x”: Value (Double, units: micrometer) is
                    the x-coordinate of the centroid of the best-fit
                    ellipse of the Trace. Required.
                
                  - “centroid\_y”: Value (Double, units: micrometer) is
                    the y-coordinate of the centroid of the best-fit
                    ellipse of the Trace. Required.
                
                  - “a”: Value is the ellipse axis ‘a’ (Double, units:
                    micrometer). Required.
                
                  - “b”: Value is the ellipse axis ‘b’ (Double, units:
                    micrometer). Required.
                
                  - “rot”: Value is the ellipse axis rotation (Double,
                    units: degrees). Positive angles are
                    counter-clockwise and negative are clockwise,
                    relative to orientation with a-axis aligned with
                    +x-direction. Required.
        
          - “TRUNCNORM”: Places fascicles in the nerve with size and
            eccentricity randomly based on a truncated normal
            distribution. Rotation of fascicles is randomly drawn from
            uniform distribution from 0 to 360 degrees.
            
              - “mu\_fasc\_diam”: The value (Double, units: micrometer)
                is the mean fascicle diameter in the distribution.
                Required.
            
              - “std\_fasc\_diam”: The value (Double, units: micrometer)
                is the standard deviation of fascicle diameter in the
                distribution. Required.
            
              - “n\_std\_diam\_limit”: The value (Double) is the limited
                number of standard deviations for the truncated normal
                fascicle diameter distribution. The value does not need
                to be an integer. Required.
            
              - “num\_fascicle\_attempt”: The value (Integer) is the
                number of different fascicles from the distribution that
                the program will attempt to place. Required.
                
                  - If num\_fascicle\_attempt does not equal
                    num\_fascicle\_placed, a warning is printed to the
                    console instructing user to reduce the number, size,
                    and/or separation of the fascicles.
            
              - “num\_fascicle\_placed”: The value (Integer) is the
                number of successfully placed fascicles in the nerve
                cross section. Automatically populated.
                
                  - If num\_fascicle\_attempt does not equal
                    num\_fascicle\_placed, a warning is printed to the
                    console instructing user to reduce the number, size,
                    and/or separation of the fascicles.
            
              - “mu\_fasc\_ecc”: The value (Double) is the mean fascicle
                eccentricity in the distribution. Must be \<= 1 and \>
                0. Set to 1 for circles. Required.
            
              - “std\_fasc\_ecc”: The value (Double, units: micrometer)
                is the standard deviation of fascicle eccentricity in
                the distribution. Required.
            
              - “n\_std\_ecc\_limit”: The value (Double) is the limited
                number of standard deviations for the truncated normal
                fascicle eccentricity distribution. Required.
            
              - “max\_attempt\_iter”: The value (Integer) is the number
                of different random locations within the nerve that the
                program will attempt to place a fascicle before skipping
                it (presumably because it cannot possibly fit in the
                nerve). We recommend using 100+. Required.
            
              - “min\_fascicle\_separation”: The value (Double, units:
                micrometer) determines the minimum distance between
                fascicle boundaries in the binary mask image that the
                pipeline will allow without throwing an error. This
                value controls the separation required between fascicles
                in the binary mask only. There is a separate parameter
                for forcing a distance (post-deformation) of the nerve
                between fascicles and between fascicles and the nerve
                boundary in sample.json. Required.
            
              - “seed”: The value (Integer) initiates the random number
                generator. Required.
        
          - “UNIFORM”: Places fascicles in the nerve with size and
            eccentricity randomly based on a uniform distribution.
            Rotation of fascicles is randomly drawn from uniform
            distribution from 0 to 360 degrees.
            
              - “lower\_fasc\_diam”: The value (Double, units:
                micrometer) is the lower limit of the uniform
                distribution for fascicle diameter. Required.
            
              - “upper\_fasc\_diam”: The value (Double, units:
                micrometer) is the upper limit of the uniform
                distribution for fascicle diameter. Required.
            
              - “num\_fascicle\_attempt”: The value (Integer) is the
                number of different fascicles from the distribution that
                the program will attempt to place. Required.
                
                  - If num\_fascicle\_attempt does not equal
                    num\_fascicle\_placed, a warning is printed to the
                    console instructing user to reduce the number, size,
                    and/or separation of the fascicles.
            
              - “num\_fascicle\_placed”: The value (Integer) is the
                number of successfully placed fascicles in the nerve
                cross section. Automatically populated.
                
                  - If num\_fascicle\_attempt does not equal
                    num\_fascicle\_placed, a warning is printed to the
                    console instructing user to reduce the number, size,
                    and/or separation of the fascicles.
            
              - “lower\_fasc\_ecc”: The value (Double) is the lower
                limit of the uniform distribution for fascicle
                eccentricity (units: micrometer). Required.
            
              - “upper\_fasc\_ecc”: The value (Double) is the upper
                limit of the uniform distribution for fascicle
                eccentricity (units: micrometer). Required.
            
              - “max\_attempt\_iter”: The value (Integer) is the number
                of different random locations within the nerve that the
                program will attempt to place a fascicle before skipping
                it (presumably because it cannot possibly fit in the
                nerve). We recommend using 100+. Required.
            
              - “min\_fascicle\_separation”: The value (Double, units:
                micrometer) determines the minimum distance between
                fascicle boundaries in the binary mask image that the
                pipeline will allow without throwing an error. This
                value controls the separation required between fascicles
                in the binary mask only. There is a separate parameter
                for forcing a distance (post-deformation) of the nerve
                between fascicles and between fascicles and the nerve
                boundary in sample.json. Required.
            
              - “seed”: The value (Integer) initiates the random number
                generator. Required.

  - Example:

{

 "global": {

   "NAME": "Alien1-1"

 },

 scalebar\_length": 1000,

 "nerve": {

   "a\_nerve": 2200,

   "b\_nerve": 1800,

   "rot\_nerve": 0

 },

 "figure": {

   "fig\_margin": 1.2,

   "fig\_dpi": 1000

 },

 "populate": {

   "mode": "UNIFORM",

   "lower\_fasc\_diam": 400,

   "upper\_fasc\_diam": 500,

   "num\_fascicle\_attempt": 15,

   "num\_fascicle\_placed": 15,

   "lower\_fasc\_ecc": 0.5,

   "upper\_fasc\_ecc": 0.7,

   "max\_attempt\_iter": 100,

   "min\_fascicle\_separation": 10,

   "seed": 120

 }

}

### model.json

1.  Named file:
    samples/\<sample\_index\>/models/\<model\_index\>/model.json

2.  Purpose: Contains user-defined modes and parameters to use in
    constructing the FEM (***Model***). We provide parameterized control
    of model geometry dimensions, cuff electrode, material assignment,
    spatial discretization of the FEM (mesh), and solution.
    Additionally, model.json stores meshing and solving statistics.

3.  Syntax: To declare this entity in
    samples/\<sample\_index\>/models/\<model\_index\>/model.json, use
    the following syntax:

{  
"modes": {  
  "rho\_perineurium": String,  
  "cuff\_shift": String,  
  "fiber\_z": String,  
  "use\_ci": Boolean  
},  
"medium": {  
  "proximal": {

"distant\_ground": Boolean,  
    "length": Double,  
    "radius": Double  
  },  
  "distal": {  
    "exist": Boolean,

"distant\_ground": Boolean,  
    "length": Double,  
    "radius": Double,

"shift": {  
      "x": Double,  
      "y": Double,  
      "z": Double  
    }  
  }  
},  
"inner\_interp\_tol": Double,

"outer\_interp\_tol": Double,  
"cuff": {  
  "preset": String,  
  "rotate": {

"pos\_ang": Double,  
    "add\_ang": Double  
  },  
  "shift": {  
    "x": Double,  
    "y": Double,  
    "z": Double  
  }  
},  
"min\_radius\_enclosing\_circle": Double,  
"mesh": {

"name": String,

"shape\_order": Integer,  
  "proximal": {

"type": {  
      "im": String,  
     "name": String  
    },  
    "hmax": Double,

"hmin": Double,

"hgrad": Double,

"hcurve": Double,  
    "hnarrow": Double,  
    "mesh\_time": Double  
  },  
  "distal": {  
    "type": {  
      "im": String,  
     "name": String  
    },  
    "hmax": Double,

"hmin": Double,

"hgrad": Double,

"hcurve": Double,  
    "hnarrow": Double,  
    "mesh\_time": Double  
  },  
  "stats": {  
    "quality\_measure": String,

    "number\_elements": Double,

    "min\_quality": Double,

    "mean\_quality": Double,

    "min\_volume": Double,  
    "volume": Double  
  }  
},  
"frequency": Double,  
"temperature": Double,  
"conductivities": {  
  "recess": String,  
  "medium": String,  
  "fill": String,  
  "insulator": String,  
  "conductor": String,  
  "endoneurium": String,  
  "perineurium": {  
    "label": String,  
    "value": Double  
  },  
  "epineurium": String  
},  
"solver": {  
  "sorder": String,  
  "name": String  
},  
"solution": {  
  "sol\_time": Double  
}  
}

1.  Properties

“modes”

  - “rho\_perineurium”: The value (String) is the
    “PerineuriumResistivityMode” that tells the program how to
    calculate the perineurium conductivity in a frequency and/or
    temperature dependent way. Required.
    
      - As listed in Enums, known “PerineuriumResistivityModes” include:
        
          - “RHO\_WEERASURIYA”: Program uses mean of circuits C and D
            from Weerasuriya 1984 (*47*) (frog sciatic nerve) to adjust
            perineurium conductivity to account for temperature and
            frequency (which are both stored in model.json).
        
          - “MANUAL”: Program uses the user-defined value of
            conductivity in “conductivities” (under “perineurium”) with
            no automated correction for frequency.

  - “cuff\_shift”: The value (String) is the “CuffShiftMode” that tells
    the program how to shift the cuff on the nerve. Required.
    
      - As listed in Enums, known modes include:
        
          - “NAÏVE\_ROTATION\_MIN\_CIRCLE\_BOUNDARY”: Program shifts the
            cuff to within a user-defined distance of the minimum
            bounding circle of the nerve sample. The direction of the
            shift is defined in the preset cuff JSON file.
        
          - “NAÏVE\_ROTATION\_TRACE\_BOUNDARY”: Program shifts the cuff
            to within a user-defined distance of the nerve trace
            boundary. The direction of the shift is defined in the
            preset cuff JSON file.
        
          - “AUTO\_ROTATION\_MIN\_CIRCLE\_BOUNDARY”: Program
            shifts/rotates the cuff to within a user-defined distance of
            the minimum bounding circle of the nerve sample to align
            with the Slide’s “fascicle\_centroid”. The direction of the
            shift is defined in the preset cuff JSON file.
        
          - “AUTO\_ROTATION\_MIN\_TRACE\_BOUNDARY”: Program
            shifts/rotates the cuff to within a user-defined distance of
            the nerve trace boundary to align with the Slide’s
            “fascicle\_centroid”. The direction of the shift is
            defined in the preset cuff JSON file.
        
          - “NONE”: Program keeps both the nerve centroid and cuff
            centered at (x,y) =(0,0) and no cuff rotation is performed.

  - “fiber\_z”: The value (String) is the “FiberZMode” that tells the
    program how to seed the NEURON fibers along the length of the FEM.
    In the current implementation of the pipeline, this value must be
    “EXTRUSION”. Required.

  - “use\_ci”: The value (Boolean), if true, tells the program whether
    to model fascicles (outer) that have a single inner as a sheet
    resistance (i.e., COMSOL “contact impedance”) to simplify the
    meshing of the model. If the value is false, the program will mesh
    the perineurium of all fascicles. Note that fascicles that have more
    than one inner per outer always have a meshed perineurium.

“medium”: The medium JSON Object contains information for the size,
position, and boundary conditions (i.e., grounded external surface) of
the proximal (i.e., cylinder containing the full length of nerve and the
cuff electrode) and distal (i.e., surrounding) medium domains. Required.

  - “proximal”: The proximal JSON Object has keys “distant\_ground”
    (Boolean) that sets the outer surface to ground if true, “length”
    (Double, units: micrometer), and “radius” (Double, units:
    micrometer) of a cylindrical medium. The proximal cylindrical medium
    is centered at the origin (x,y,z)=(0,0,0), where the (x,y)-origin is
    the centroid of the nerve sample (i.e., best-fit ellipse of the
    Trace/Nerve), and extends into only the positive z-direction for the
    length of the nerve. A warning is printed to the console if the user
    sets “distant\_ground” to true AND a distal domain exists (see
    “distal” below). Required.

  - “distal”: The distal JSON Object has keys analogous to the
    “proximal” JSON Object, but contains additional keys “exist”
    (Boolean) and “shift” (JSON Object containing key-values pairs
    (Doubles)). The “exist” key allows the user to toggle the existence
    of the distal medium, which is intended to be used to apply coarser
    meshing parameters than in the proximal medium (which contains the
    nerve and cuff electrode along the full length of the nerve). The
    “shift” JSON Object provides control for the user to move the
    distal medium around the proximal medium (x,y,z) (Double, units:
    micrometer). Optional.

“inner\_interp\_tol”: The value (Double) sets the relative tolerance for
the representation of the inner trace(s) in COMSOL. When the value is
set to 0, the curve is jagged, and increasing the value of this
parameter increases the smoothness of the curve. COMSOL’s “closed curve”
setting interpolates the points of the curve with continuous first- and
second-order derivatives. Generally, we find an interpolation tolerance
of \~0.01 to be appropriate, but the user should check that the
interpolation tolerance is set correctly for their input nerve sample
morphology. Required.

“outer\_interp\_tol”: The value (Double) sets the relative tolerance for
the representation of the outer trace(s) in COMSOL. When the value is
set to 0, the curve is jagged, and increasing the value of this
parameter increases the smoothness of the curve. COMSOL’s “closed curve”
setting interpolates the points of the curve with continuous first- and
second-order derivatives. Generally, we find an interpolation tolerance
of \~0.01 to be appropriate, but the user should check that the
interpolation tolerance is set correctly for their input nerve sample
morphology. Required.

“cuff”: The cuff JSON Object contains key-value pairs that define which
cuff to model on the nerve in addition to how it is placed on the nerve
(i.e., rotation and translation). If the user would like to loop over
preset cuff designs, then they must create a ***Model*** (model index)
for each cuff preset. Required.

  - “preset”: The value (String) indicates which cuff to model, selected
    from the list of filenames of the “preset” cuffs in
    config/system/cuffs/\<filename\>.json. Required.

  - “rotate”: Contains two keys: “pos\_ang” (Automatically populated
    based on “CuffShiftMode”, i.e., “cuff\_shift” parameter in
    ***Model***) and “add\_ang” (Optionally set by user to rotate cuff
    by an additional angle).
    
      - “pos\_ang” (Double, units: degrees) is calculated by the
        pipeline for the “AUTO” CuffShiftModes.
    
      - “add\_ang” (Double, units: degrees) is user-defined and adds
        additional rotation in the counterclockwise direction. If the
        parameter is not specified, the default value is 0. Optional.

  - “shift”: Contains three keys: “x”, “y”, and “z”. Automatically
    calculated based on “CuffShiftMode”.
    
      - Each key defines the translation of the cuff in the Cartesian
        coordinate system (Double, units: micrometer). The values are
        automatically populated by the pipeline based on the
        “CuffShiftMode” (i.e., “cuff\_shift” parameter within
        “modes”). Origin (x,y) = (0,0) corresponds to the centroid
        of the nerve sample (or fascicle best-fit ellipse of the Trace
        if monofascicular), and shift in z-direction is along the
        proximal medium’s (i.e., the nerve’s) length relative to the
        cuff “Center” (defined in preset JSON file).

“min\_radius\_enclosing\_circle”: The value (Double, units: micrometer)
is automatically defined in the program with the radius of the minimum
bounding circle of the sample, which is used for placing the cuff on the
nerve for certain “cuff\_shift” modes. Automatically calculated.

“mesh”: The mesh JSON Object contains key-value pairs that define
COMSOL’s meshing parameters (required, user-defined) and resulting
meshing statistics (automatically calculated).

  - “name”: Mesher identity (String) to use. In current pipeline
    implementation, only COMSOL is supported (e.g., “COMSOL Multiphysics
    5.5”). Required.

  - “shape\_order”: Order of geometric shape functions (Integer) (e.g.,
    quadratic = 2). Required.

<!-- end list -->

  - “proximal”: Meshing parameters for the proximal cylindrical domain
    (as defined in “medium”). Required.
    
      - “type”: JSON Object containing parameters/definitions specific
        to meshing discretization method (e.g., free tetrahedral
        “ftet”). We recommend free tetrahedral meshes. Required.
        
          - “im”: COMSOL indexing prefix (String) (e.g., free
            tetrahedral “ftet”). Required.
        
          - “name”: COMSOL system name (String) for the created mesh
            (e.g., “FreeTet”). Required.
    
      - “hmax”: Maximum element size (Double, units: micrometer). We
        recommend between 1000-4000. Required.
    
      - “hmin”: Minimum element size (Double, units: micrometer). We
        recommend 1. Required.
    
      - “hgrad”: Maximum element growth (Double). We recommend between
        1.8-2.5. Required.
    
      - “hcurve”: Curvature factor (Double). We recommend 0.2. Required.
    
      - “hnarrow”: Resolution of narrow regions (Double). We recommend
        1. Required.
    
      - “mesh\_time”: CPU time required for the mesh to build (Double,
        units: milliseconds). Automatically populated.

  - “distal”: meshing parameters for the distal cylindrical domain (as
    defined in “medium”). Required if distal domain present (see
    “medium”).
    
      - “type”: JSON Object containing parameters/definitions specific
        to meshing discretization method (e.g., free tetrahedral
        “ftet”). We recommend free tetrahedral meshes. Required.
        
          - “im”: COMSOL indexing prefix (String) (e.g., free
            tetrahedral “ftet”). Required.
        
          - “name”: COMSOL system name (String) for the created mesh
            (e.g., “FreeTet”). Required.
    
      - “hmax”: Maximum element size (Double, units: micrometer). We
        recommend between 1000-4000. Required.
    
      - “hmin”: Minimum element size (Double, units: micrometer). We
        recommend 1. Required.
    
      - “hgrad”: Maximum element growth (Double). We recommend between
        1.8-2.5. Required.
    
      - “hcurve”: Curvature factor (Double). We recommend 0.2. Required.
    
      - “hnarrow”: Resolution of narrow regions (Double). We recommend
        1. Required.
    
      - “mesh\_time”: CPU time required for the mesh to build (Double,
        units: milliseconds). Automatically populated.

  - “stats”: Meshing statistics. See COMSOL documentation for more
    details. Automatically populated.
    
      - “quality\_measure”: (String) (e.g., “skewness”, “maxangle”,
        “volcircum”, “vollength”, “condition”, or “growth”)
    
      - “number of elements”: (Integer)
    
      - “min\_quality”: (Double)
    
      - “mean\_quality”: (Double)
    
      - “min\_volume”: (Double)
    
      - “volume”: (Double)

“frequency”: Defines the frequency value used for frequency-dependent
material conductivities (Double, unit: Hz). Required only if
“PerineuriumResistivityMode” is “RHO\_WEERASURIYA”.

“temperature”: Defines the temperature of the nerve environment, which
is used to define temperature-dependent material conductivity and ion
channel mechanisms in NEURON (Double, unit: Celsius). Required (user
must verify \*.MOD files will adjust Q10 values for temperature,
verified temperature is 37 °C).

“conductivities”: The conductivities JSON Object contains key-value
pairs that assign materials (either previously defined in materials.json
(String), or explicitly defined in place (JSON Object)) to material
functions (i.e., cuff “insulator”, contact “conductor”, contact
“recess”, cuff “fill”, “endoneurium”, “perineurium”, “epineurium”).
All materials functions that are assigned to domains in the part
primitives are required. If a contact primitive contains a selection for
recessed domain, the recess material must be assigned even if there is
no recessed domain in the preset’s parameterized implementation.

  - If the material is defined in place, the JSON Object value is of the
    following structure:
    
      - “label”: Communicates type of material assigned to domains
        (String). The label is used to assign materials to domains.
        Required.
    
      - “value”: Required. Material conductivity for isotropic materials
        (String, unit: S/m) OR (String, “anisotropic”) with additional
        keys:
        
          - “sigma\_x”, “sigma\_y”, “sigma\_z” each with values (String,
            unit: S/m). Required.

“solver”: The solver JSON Object contains key-value pairs to control the
solver. Required.

  - “sorder”: Order of solution shape functions (String) (e.g.,
    quadratic). Required.

  - “name”: Solver identity (String) to use. In current pipeline
    implementation, only COMSOL is supported (e.g., “COMSOL Multiphysics
    5.5”). Required.

“solution”: The solution JSON Object contains key-value pairs to keep
record of FEM solver processes. Currently, the only information stored
in this JSON Object is the CPU solution time (“sol\_time”, units:
milliseconds). Optional.

1.  Example:

{  
"modes": {  
  "rho\_perineurium": "RHO\_WEERASURIYA",  
  "cuff\_shift": "MIN\_CIRCLE\_BOUNDARY",  
  "fiber\_z": "EXTRUSION",  
  "use\_ci": true  
},  
"medium": {  
  "proximal": {  
    "distant\_ground": false,  
    "length": 25000,  
    "radius": 3000  
  },  
  "distal": {  
    "exist": true,  
    "distant\_ground": true,  
    "length": 25000,  
    "radius": 5000,

"shift": {  
      "x": 0,  
      "y": 0,  
      "z": 0  
    }  
  }  
},  
"inner\_interp\_tol": 0.01,

"outer\_interp\_tol": 0.01,  
"cuff": {  
  "preset": "CorTec300.json",  
  "rotate": {  
    "add\_ang": 0,  
    "pos\_ang": 143.1780701822382  
  },  
  "shift": {  
    "x": 13.596123436622277,  
    "y": 62.55712593704458,  
    "z": 0  
  }  
},  
"min\_radius\_enclosing\_circle": 78.985163169824,  
"mesh": {

"name": "COMSOL Multiphysics 5.5",

"shape\_order": 2,  
  "proximal": {  
    "type": {  
      "im": "ftet",  
      "name": "FreeTet"  
    },  
    "hmax": 4000,

"hmin": 10,

"hgrad": 1.8,

"hcurve": 0.2,  
    "hnarrow": 1,

"mesh\_time": 35186.652381  
  },  
  "distal": {

"type": {  
      "im": "ftet",  
      "name": "FreeTet"  
    },

"hmax": 4000,

"hmin": 10,

"hgrad": 1.8,

"hcurve": 0.2,

"hnarrow": 1,  
    "mesh\_time": 3196.938087  
  },  
  "stats": {

"quality\_measure": "vollength",

"number\_elements": 1171823,

"min\_quality": 0.244,

"mean\_quality": 0.7237,

"min\_volume": 19.42,  
    "volume": 1954000000000.0  
  }  
},  
"frequency": 1, // in this example, no change in material properties
occurs  
"temperature": 37,  
"conductivities": {  
  "recess": "saline",  
  "medium": "muscle",  
  "fill": "saline",  
  "insulator": "silicone",  
  "conductor": "platinum",  
  "endoneurium": "endoneurium",  
  "perineurium": {  
    "label": "RHO\_WEERASURIYA @ 1 Hz",  
    "value": "0.0008703220191470844"  
  },  
  "epineurium": "epineurium"  
},  
"solver": {  
  "sorder": "quadratic",  
  "name": "COMSOL Multiphysics 5.5"  
},  
"solution": {  
  "sol\_time": 194028.727942  
}  
}

### sim.json

1.  Named file: config/user/sims/\<sim\_index\>.json

2.  Purpose: Instructs the pipeline on which user-defined parameters to
    use in constructing NEURON simulation directories (***Sim***). We
    provide parameterized control of cuff electrode contact weighting,
    fiber model and placement in the FEM, extracellular stimulation
    waveform, intracellular stimulation, flags for to indicate which
    outputs to save (e.g., state variables of channel gating mechanisms,
    transmembrane potential, intracellular stimulation), and stimulation
    threshold-finding protocol.

3.  Syntax: To declare this entity in config/user/sims/, use the
    following syntax:

{

"n\_dimensions": Integer,  
"active\_srcs": {  
  "CorTec300.json": \[\[Double, Double\]\], // for example  
  "default": \[\[1, -1\]\]  
},  
"fibers": {  
  "plot": Boolean,  
  "mode": String,  
  "xy\_trace\_buffer": Double,  
  "z\_parameters": {  
    "diameter": \[Double\],  
    "min": Double,  
    "max": Double,  
    "offset": Double,  
    "seed": Integer  
  },  
  
  // EXAMPLE XY Parameters for CENTROID (from best-fit ellipse of the
Trace)  
  "xy\_parameters": {  
    "mode": "CENTROID"  
  },  
  
  // EXAMPLE XY Parameters for UNIFORM\_COUNT  
  "xy\_parameters": {  
    "mode": "UNIFORM\_COUNT",  
    "count": Integer,  
    "seed": Integer  
  },  
  
  // EXAMPLE XY Parameters for WHEEL  
  "xy\_parameters": {  
    "mode": "WHEEL",  
    "spoke\_count": Integer,  
    "point\_count\_per\_spoke": Integer,  
    "find\_centroid": Boolean, // centroid of inner polygon  
    "angle\_offset": Double,

"angle\_offset\_is\_in\_degrees": Boolean  
  },  
  
  // EXAMPLE XY Parameters for EXPLICIT  
  "xy\_parameters": {  
    "mode": "EXPLICIT"  
  },  
  
  // EXAMPLE XY Parameters for UNIFORM\_DENSITY  
  "xy\_parameters": {  
    "mode": "UNIFORM\_DENSITY",

"top\_down": Boolean,

// top\_down is true

"target\_density": Double,

"minimum\_number": Integer,

// top\_down is false

"target\_number": Integer,  
    "maximum\_number": Integer,

// for both top\_down is true and false

"seed": Integer  
  }  
},

"waveform": {

"plot": Boolean,  
  "global": {  
    "dt": Double,  
    "on": Double,  
    "off": Double,  
    "stop": Double  
  },  
  
  // EXAMPLE WAVEFORM for MONOPHASIC\_PULSE\_TRAIN  
  "MONOPHASIC\_PULSE\_TRAIN": {  
    "pulse\_width": Double,

"pulse\_repetition\_freq": Double,  
    "digits": Integer  
  },  
  
  // EXAMPLE WAVEFORM for SINUSOID  
  "SINUSOID": {

"pulse\_repetition\_freq": Double,  
    "digits": Integer  
  },  
  
  // EXAMPLE WAVEFORM for BIPHASIC\_FULL\_DUTY  
  "BIPHASIC\_FULL\_DUTY": {

"pulse\_repetition\_freq": Double,  
    "digits": Integer  
  },  
  
  // EXAMPLE WAVEFORM for BIPHASIC\_PULSE\_TRAIN  
  "BIPHASIC\_PULSE\_TRAIN": {  
    "pulse\_width": Double,  
    "inter\_phase": Double,

"pulse\_repetition\_freq": Double,  
    "digits": Integer  
  },  
  
  // EXAMPLE WAVEFORM for
BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW  
  "BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW": {  
    "pulse\_width\_1": Double,  
    "pulse\_width\_2": Double,  
    "inter\_phase": Double,

"pulse\_repetition\_freq": Double,  
    "digits": Integer  
  },  
  
  // EXAMPLE WAVEFORM for EXPLICIT  
  "EXPLICIT": {  
    "index": Integer,  
    "dt\_atol": Double,

"period\_repeats ": Integer  
  }  
},

"intracellular\_stim": {  
  "times": {  
    "pw": Double,  
    "IntraStim\_PulseTrain\_delay": Double,

"IntraStim\_PulseTrain\_dur": Double  
  },  
  "pulse\_repetition\_freq": Double,  
  "amp": Double,  
  "ind": Integer  
},

"saving": {  
  "space": {

"vm": Boolean,

"gating": Boolean,

"times": \[Double\],

},  
  "time": {

"vm": Boolean,

"gating": Boolean,

"istim": Boolean,

"locs": \[Double\] OR String

}  
},

// EXAMPLE PROTOCOL for FINITE\_AMPLITUDES  
"protocol": {  
  "mode": "FINITE\_AMPLITUDES",

"initSS": Double,

"dt\_initSS": Double,  
  "amplitudes": \[Double, Double, ...\]  
},

// EXAMPLE PROTOCOL for ACTIVATION\_THRESHOLD  
"protocol": {  
  "mode": "ACTIVATION\_THRESHOLD",

"initSS": Double,

"dt\_initSS": Double,  
  "threshold": {  
    "value": Double,  
    "n\_min\_aps": Integer,

"ap\_detect\_location": Double  
  },  
  "bounds\_search": {

"mode": "ABSOLUTE\_INCREMENT",

"top": Double,

"bottom": Double,

"step": Double  
  },  
  "termination\_criteria": {  
    "mode": "ABSOLUTE\_DIFFERENCE",  
    "percent": Double  
  }  
},

// EXAMPLE PROTOCOL for BLOCK\_THRESHOLD  
"protocol": {  
  "mode": "BLOCK\_THRESHOLD",

"initSS": Double,

"dt\_initSS": Double,  
  "threshold": {  
    "value": Double,  
    "n\_min\_aps": Integer,

"ap\_detect\_location": Double  
  },  
  "bounds\_search": {  
    "mode": "PERCENT\_INCREMENT",  
    "step": Double,

"top": Double,

"bottom": Double  
  },  
  "termination\_criteria": {  
    "mode": "PERCENT\_DIFFERENCE",  
    "percent": Double  
  }  
},

"supersampled\_bases": {  
  "generate": Boolean,  
  "use": Boolean,

"dz": Double,

"source\_sim": Integer  
 }  
}

1.  Properties:

“n\_dimensions”: The value (Integer) is the number of parameters in
***Sim*** for which a list is provided rather than a single value. The
user sets the number of parameters they are looping over (e.g., if
looping over waveform pulse width and fiber diameter, n\_dimensions =
2). We included this control to prevent the user from accidentally
creating unintended NEURON simulations. The pipeline will only loop over
the first n-dimensions. Required.

“active\_srcs”: The value is a JSON Object containing key-value pairs of
contact weightings for preset cuffs. Each value (List\[List\[Double\]\])
is the contact weighting to use to make extracellular potentials inputs
to NEURON simulations. The values should not exceed +/-1 in magnitude,
otherwise an error is thrown. For monopolar cuff electrodes, the value
should be either +1 or -1. For cuff electrodes with more than one
contact (2+), the sum of weightings should be +1, -1, or 0. If the
preset cuff is not a key in active\_srcs, the list of contact weightings
for the “default” key is used. Required. The potentials/ for a single
fiber are calculated in the following way for the default weighting:

"default": \[\[1, -1\]\] // \[\[weight<sub>1</sub> (for src 1 on),
weight<sub>2</sub> (for src 2 on)\]\]

\[potentials = (weight_{1})*bases_{1}(x,\ y,\ z) + (weight_{2})*bases_{2}(x,\ y,\ z)\]

\[potentials = (1)*bases_{1}\left( x,\ y,\ z \right) + ( - 1)*bases_{2}(x,\ y,\ z)\]

The value of potentials/ is applied to a model fiber in NEURON
multiplied by the stimulation amplitude, which is either from a list of
finite amplitudes or a binary search for thresholds:

\[V_{e} = (amplitude)*potentials\]

“fibers”: The value is a JSON Object containing key-value pairs that
define how potentials are sampled in the FEM for application as
extracellular potentials in NEURON (i.e., the Cartesian coordinates of
the midpoint for each compartment along (i.e., section or segment) the
length of the fiber). Required.

  - “plot”: The value (Boolean) tells the program to plot the fiber
    (x,y)-coordinates for the user to inspect. A figure window pops up
    on the user’s screen during the pipeline run. Required.

  - “mode”: The value (String) is the “FiberGeometry” mode that tells
    the program which fiber geometries to simulate in NEURON. Required.
    
      - As listed in Enums, known modes include:
        
          - “MRG\_DISCRETE” (published MRG fiber model)
        
          - “MRG\_INTERPOLATION” (interpolates the discrete diameters
            from published MRG fiber models)
        
          - “TIGERHOLM” (published C-fiber model)
        
          - “SUNDT” (published C-fiber model)
        
          - “RATTAY” (published C-fiber model)
    
      - For a user to simulate a novel fiber type using the pipeline,
        they must define the spatial discretization of points within the
        config/system/fiber\_z.json file to match the dimensions of the
        fiber compartments connected in NEURON. The “FiberGeometry” mode
        and parameters in the “fibers” JSON Object in ***Sim*** must
        match the keys in config/system/fiber\_z.json to select and
        define a fiber type (e.g., MRG requires specification of fiber
        “diameters”).

  - “xy\_trace\_buffer”: The value (Double, units: micrometer) indicates
    the minimum required distance between the (x,y)-coordinates of a
    given fiber and the inner’s boundary. Since the domain boundaries
    are modeled in COMSOL as an interpolation curve, the exact
    morphology boundary coordinates read into COMSOL will be very close
    to (but not exactly equal to) those used in Python to seed fiber
    locations. To protect against instances of fibers falling within the
    nerve boundary traces in the exact Python traces, but not in
    COMSOL’s interpolation of those traces, we provided this
    parameter. Required.

  - “z\_parameters”: The value is a JSON Object containing key-value
    pairs to instruct the system in seeding fibers along the length of
    the nerve. Required.
    
      - “diameter”: The value (Double or List\[Double\], units:
        micrometer) is the diameter of the fiber models that the user is
        simulating in NEURON. Required.
    
      - “min”: the value (Double or List\[Double\], units: micrometer)
        is the distal extent of the seeded fiber along the length of the
        nerve closer to z = 0. Optional: if min and max are not both
        provided then the fiber length is assumed to be the proximal
        medium length (see model.json).
    
      - “max”: The value (Double or List\[Double\] , units: micrometer)
        is the distal extent of the seeded fiber along the length of the
        nerve closer to z = length of the proximal medium (as defined in
        model.json, the length of the nerve). Optional: if min and max
        are not both provided then the fiber length is assumed to be the
        proximal medium length by default.
    
      - “offset”: The value (Double or List\[Double\]) is the fraction
        of the node-node length (myelinated fibers) or segment length
        (unmyelinated fibers) that the center coordinate of the fiber is
        shifted along the z-axis from the longitudinal center of the
        proximal medium. Optional, but if not defined, the offset will
        be randomly selected between +/- 0.5 section/segment length; to
        avoid the randomized longitudinal placement, set the offset
        value to ‘0’ for no offset.
    
      - “seed”: The value (Integer) seeds the random number generator
        before any random offsets are created. Required only if “offset”
        is not defined, in which case the program will use a random
        offset.

  - “xy\_parameters”: The value is a JSON Object containing key-value
    pairs to instruct the system in seeding fiber locations at which to
    sample potentials inside inners in the nerve cross section (**Fig.
    S8**). Include only *one* version of this block in your sim.json
    file. Required.

> “mode”: The value (String) is the “FiberXYMode” mode that tells the
> program how to seed fiber locations inside each inner in the nerve
> cross section. Required.

  - As listed in Enums, known modes include:
    
      - “CENTROID”: Place one fiber at the centroid (i.e., from the
        best-fit ellipse of the inner) of each inner.
        
          - No parameters required.
    
      - “UNIFORM\_COUNT”: Randomly place the same number of fibers in
        each inner, regardless of inner’s size.
        
          - “count”: The value (Integer) is the number of fibers per
            inner. Required.
        
          - “seed”: The value (Integer) is the seed for the random
            number generator that is instantiated before the point
            picking algorithm for fiber (x,y)-coordinates starts.
            Required.
    
      - “WHEEL”: Place fibers in each inner following a pattern of
        radial spokes out from the geometric centroid.
        
          - “spoke\_count”: The value (Integer) is the number of radial
            spokes. Required.
        
          - “point\_count\_per\_spoke”: The value (Integer) is the
            number of fibers to place on each spoke out from the
            centroid (i.e., excluding the centroid). Required.
        
          - “find\_centroid”: The value (Boolean), if true, tells the
            program to include the geometric centroid as a fiber
            coordinate. Required.
        
          - “angle\_offset”: The value (Double, either degrees or
            radians depending on next parameter,
            “angle\_offset\_is\_in\_degrees”) sets the direction of
            the first spoke in the wheel. The rest of the spokes are
            equally spaced (radially) based on the “spoke\_count”.
            Required.
        
          - “angle\_offset\_is\_in\_degrees”: The value (Boolean), if
            true, tells the program to interpret “angle\_offset” as
            degrees. If false, the program interprets “angle\_offset” in
            radians. Required.
    
      - “EXPLICIT”: The mode looks for the “explicit.txt” file that the
        user saved in the simulation directory
        (**samples/\<sample\_index\>/models/\<model\_index\>/sims/\<sim
        index\>/**) for user-specified fiber (x,y)-coordinates (see
        config/templates/explicit.txt). Note, this file is only required
        if the user is using the “EXPLICIT” “FiberXYMode”. An error is
        thrown if any explicitly defined coordinates are not inside any
        inners.
        
          - No parameters required.
    
      - “UNIFORM\_DENSITY”: Place fibers randomly in each inner to
        achieve a consistent number of fibers per unit area.
        
          - “top\_down”: The value (Boolean) dictates how the pipeline
            determines how many fibers to seed in each inner. Required.
            
              - If “top\_down” is true, the program determines the
                number of fibers per inner with the “target\_density”.
                If the number of fibers in an inner is less than the
                “minimum\_number”, then the minimum number is used.
                
                  - “target\_density”: The value (Double) is the density
                    (fibers/µm<sup>2</sup>). Required only if
                    “top\_down” is true.
                
                  - “minimum\_number”: The value (Integer) is the
                    minimum number of fibers that the program will place
                    in an inner. Required only if “top\_down” is true.
            
              - If “top\_down” is false (i.e., bottom-up), the program
                determines the number of fibers per unit area (i.e.,
                fiber density) with “target\_number” and the area of the
                smallest inner. If the number of fibers in an inner is
                more than the “maximum\_number”, then the maximum number
                is used.
                
                  - “target\_number”: The value (Integer) is the number
                    of fibers placed in the smallest inner. Required
                    only if “top\_down” is false.
                
                  - “maximum\_number”: The value (Integer) is the
                    maximum number of fibers placed in the largest
                    inner. Required only if “top\_down” is false.
        
          - “seed”:  The value (Integer) is the seed for the random
            number generator that is instantiated before the point
            picking algorithm for fiber (x,y)-coordinates starts.
            Required.

“waveform”: The waveform JSON Object contains key-value pairs to
instruct the system in setting global time discretization settings and
stimulation waveform parameters (**Fig. S9**). Required.

  - “plot”: The value (Boolean) turns plotting of the waveform to a
    figure on/off as each waveform is written to file. A figure is
    displayed to the user’s screen during the pipeline run.

  - “global”: the value (JSON Object) contains key-value pairs that
    define NEURON time discretization parameters. Required.
    
      - “dt”: The value (Double, units: milliseconds) is the time step
        used in the NEURON simulation for fiber response to electrical
        stimulation. Required.
    
      - “on”: The value (Double, units: milliseconds) is the time when
        the extracellular stimulation is turned on. Required.
    
      - “off”: The value (Double, units: milliseconds) is the time when
        the extracellular stimulation is turned off. Required.
    
      - “stop”: The value (Double, units: milliseconds) is the time when
        the simulation stops. Required.

The user must also provide **<span class="underline">one</span>** of the
following JSON Objects containing “WaveformMode”-specific parameters.
The user can only loop parameters for one type of waveform in a
***Sim***.

Note: the “digits” parameter for the following “WareformModes” sets the
precision of the unscaled current amplitude. For waveforms that are only
ever +/-1 and 0 (e.g., MONOPHASIC\_PULSE\_TRAIN, BIPHASIC\_FULL\_DUTY,
BIPHASIC\_PULSE\_TRAIN), the user can represent the waveform faithfully
with 1 digit of precision. However, for waveforms that assume
intermediate values (e.g., SINUSOID,
BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW, EXPLICIT) more digits
of precision may be required to achieve numerical accuracy. An excessive
number of digits of precision will increase computational load and waste
storage resources.

Note: if one of the parameter values in the “WaveformMode” JSON Object
is a list, then there are n\_sim/ folders created for as many waveforms
as parameter values in the list. If more than one parameter value is a
list, then there are n\_sim/ folders created for each combination of
waveform parameters among the lists (i.e., the Cartesian product).

  - “MONOPHASIC\_PULSE\_TRAIN”
    
      - “pulse\_width”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration (“width”) of the monophasic
        rectangular pulse. Required.
    
      - “pulse\_repetition\_freq”: The value (Double, or List\[Double\],
        units: Hz) is the rate at which individual pulses are delivered.
        Required.
    
      - “digits”: The value (Integer) is the number of digits of
        precision used in saving the waveform to file. Required.

  - “SINUSOID”
    
      - “pulse\_repetition\_freq”: The value (Double, or List\[Double\],
        units: Hz) is the frequency of the sinusoid. Required.
    
      - “digits”: The value (Integer) is the number of digits of
        precision used in saving the waveform to file. Required.

  - “BIPHASIC\_FULL\_DUTY”: This waveform consists of biphasic symmetric
    rectangular pulses, where there is no “off” time between repetitions
    of the biphasic pulse, hence the “full duty cycle” designation.
    Thus, the phase width (i.e., the duration of one phase in the
    symmetric pulse) is equal to half of the period, as defined by the
    specified “pulse\_repetition\_freq”. This waveform is a special case
    of “BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW” (below).
    
      - “pulse\_repetition\_freq”: The value (Double, or List\[Double\],
        units: Hz) is the rate at which individual pulses are delivered.
        Required.
    
      - “digits”: The value (Integer) is the number of digits of
        precision used in saving the waveform to file. Required.

  - “BIPHASIC\_PULSE\_TRAIN”: This waveform consists of biphasic
    symmetric rectangular pulses, where the phase width (i.e., the
    duration of one phase of the symmetric pulse) is defined by
    “pulse\_width” and the two phases of the biphasic symmetric pulses
    may be spaced by a gap defined by “inter\_phase”. This waveform is a
    special case of “BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW”
    (below).
    
      - “pulse\_width”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration (“width”) of one phase in the
        biphasic rectangular pulse. Required.
    
      - “inter\_phase”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration of time between the first and
        second phases in the biphasic rectangular pulse. Required.
    
      - “pulse\_repetition\_freq”: The value (Double, or List\[Double\],
        units: Hz) is the rate at which individual pulses are delivered.
        Required.
    
      - “digits”: the value (Integer) is the number of digits of
        precision used in saving the waveform to file. Required.

  - “BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW”: This waveform
    consists of biphasic rectangular pulses that are charged-balanced
    (i.e., the charge of the first phase is equal to the charge of the
    second phase), but can be defined to be asymmetrical, such that the
    two phases can have different durations, as defined by
    “pulse\_width\_1” and “pulse\_width\_2”. Further, the two phases
    of the biphasic pulses may be spaced by a gap defined by
    “inter\_phase”.
    
      - “pulse\_width\_1”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration (“width”) of the first phase
        (positive amplitude) in the biphasic rectangular pulse.
        Required.
    
      - “pulse\_width\_2”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration (“width”) of the second phase
        (negative amplitude) in the biphasic rectangular pulse.
        Required.
    
      - “inter\_phase”: The value (Double, or List\[Double\], units:
        milliseconds) is the duration of time between the primary and
        secondary phases in the biphasic rectangular pulse (amplitude is
        0). Required.
    
      - “pulse\_repetition\_freq”: The value (Double, or List\[Double\],
        units: Hz) is the rate at which individual pulses are delivered.
        Required.
    
      - “digits”: The value (Integer) is the number of digits of
        precision used in saving the waveform to file. Required.

  - “EXPLICIT”
    
      - “index”: The value (Integer) is the index of the explicit
        user-provided waveform stored in
        config/user/waveforms/\<waveform index\>.dat with the time step
        on the first line followed by the current amplitude value
        (unscaled, maximum amplitude +/- 1) at each time step on
        subsequent lines. Required.
    
      - “dt\_atol”: The value (Double, units: milliseconds) is the
        tolerance allowed between the time step defined in the explicit
        waveform file and the timestep used in the NEURON simulations
        (see “global” above). If the difference in time step is larger
        than “dt\_atol”, the user’s explicit waveform is interpolated
        and resampled at the “global” timestep used in NEURON using
        SciPy’s Signal Processing package (scipy.signal) (*31*).
        Required.
    
      - “period\_repeats”: The number of times (Integer) the input
        signal is repeated between when the stimulation turns “on” and
        “off”. The signal is padded with zeros between simulation
        start (i.e., t=0) and “on”, as well as between “off” and “end”.
        Additionally, the signal is padded with zeros between “on” and
        “off” to accommodate for any extra time after the number of
        period repeats and before “off”. Required.

“intracellular\_stim”: The value (JSON Object) contains key-value pairs
to define the settings of the monophasic pulse train of the
intracellular stimulus. Required.

  - “times”: The key-value pairs define the time durations
    characteristic of the intracellular stimulation. Required.
    
      - “pw”: The value (Double, units: milliseconds) defines the pulse
        duration of the intracellular stimulation. Required.
    
      - “IntraStim\_PulseTrain\_delay”: The value (Double, units:
        milliseconds) defines the delay from the start of the simulation
        (i.e., t=0) to the onset of the intracellular stimulation.
        Required.
    
      - “IntraStim\_PulseTrain\_dur”: The value (Double, units:
        milliseconds) defines the duration from the start of the
        simulation (i.e., t=0) to the end of the intracellular
        stimulation. Required.

  - “pulse\_repetition\_freq”: The value (Double, units: Hz) defines the
    intracellular stimulation frequency. Required.

  - “amp”: The value (Double, units: nA) defines the intracellular
    stimulation amplitude. Required.

  - “ind”: The value (Integer) defines the section index (unmyelinated)
    or node of Ranvier number (myelinated) receiving the intracellular
    stimulation. The number of sections/nodes of Ranvier is indexed from
    0 and starts at the end of the fiber closest to z = 0. Required.

“saving”: The value (JSON Object) contains key-value pairs to define
which state variables NEURON will save during its simulations and at
which times/locations. Required.

  - “space”:
    
      - “vm”: The value (Boolean), if true, tells the program to save
        the transmembrane potential at all segments (unmyelinated) and
        sections (myelinated) at the time stamps defined in “times” (see
        below). Required.
    
      - “gating”: The value (Boolean), if true, tells the program to
        save channel gating parameters at all segments (unmyelinated)
        and sections (myelinated) at the time values defined in “times”
        (see below). Note: Only implemented for MRG fibers. Required.
    
      - “times”: The value (List\[Double\], units: ms) contains the
        times in the simulation at which to save the values of the state
        variables (i.e., “gating” or “vm”) that the user has selected to
        save for all segments (unmyelinated) and sections (myelinated).
        Required.

  - “time”:
    
      - “vm”: The value (Boolean), if true, tells the program to save
        the transmembrane potential at each time step at the locations
        defined in “locs” (see below). Required.
    
      - “gating”: The value (Boolean), if true, tells the program to
        save the channel gating parameters at each time step at the
        locations defined in “locs” (see below). Note: Only implemented
        for MRG fibers. Required.
    
      - “istim”: The value (Boolean), if true, tells the program to save
        the applied intracellular stimulation at each time step.
        Required.
    
      - “locs”: The value (List\[Double\] or String, units: none)
        contains the locations (defined as a decimal percentage, e.g.,
        0.1 = 10% along fiber length) at which to save the values of the
        state variables that the user has selected to save for all
        timesteps. Alternatively, the user can use the value “all”
        (String) to prompt the program to save the state variables at
        all segments (unmyelinated) and sections (myelinated). Required.

“protocol”: 

  - “mode”: The value (String) is the “NeuronRunMode” that tells the
    program to run activation thresholds, block thresholds, or a list of
    extracellular stimulation amplitudes. Required.
    
      - As listed in Enums, known “NeuronRunModes” include:
        
          - “ACTIVATION\_THRESHOLDS”
        
          - “BLOCK\_THRESHOLDS”
        
          - “FINITE\_AMPLITUDES”

  - “initSS”: The value (Double, hint: should be negative or zero,
    units: milliseconds) is the time allowed for the system to reach
    steady state before starting the simulation proper. Required.

  - “dt\_initSS”: The value (Double, units: milliseconds) is the time
    step (usually larger than “dt” in “global” JSON Object (see above))
    used to reach steady state in the NEURON simulations before starting
    the simulation proper. Required.

  - “amplitudes”: The value (List\[Double\], units: mA) contains
    extracellular current amplitudes to simulate. Required if running
    “FINITE\_AMPLITUDES” “NeuronRunMode”.

  - “threshold”: The JSON Object contains key-value pairs to define what
    constitutes threshold being achieved. Required for threshold finding
    protocols (i.e., “ACTIVATION\_THRESHOLDS” and “BLOCK\_THRESHOLDS”)
    only.
    
      - “value”: The value (Double, units: mV) is the transmembrane
        potential that must be crossed with a rising edge for the NEURON
        code to count an action potential. Required for threshold
        finding protocols (i.e., “ACTIVATION\_THRESHOLDS” and
        “BLOCK\_THRESHOLDS”) only.
    
      - “n\_min\_aps”: The value (Integer) is the number of action
        potentials that must be detected for the amplitude to be
        considered above threshold. Required for threshold finding
        protocols (i.e., “ACTIVATION\_THRESHOLDS” and
        “BLOCK\_THRESHOLDS”) only.
    
      - “ap\_detect\_location”: The value (Double) is the location
        (range 0 to 1, i.e., 0.9 is 90% of the fiber length in the
        +z-direction) where action potentials are detected for threshold
        finding protocols (i.e., “ACTIVATION\_THRESHOLDS” or
        “BLOCK\_THRESHOLDS”). Note: If using fiber models with passive
        end nodes, the user should not try to detect action potentials
        at either end of the fiber. Required for threshold finding
        protocols (i.e., “ACTIVATION\_THRESHOLDS” and
        “BLOCK\_THRESHOLDS”) only.

  - “bounds\_search”: the value (JSON Object) contains key-value pairs
    to define how to search for upper and lower bounds in binary search
    algorithms. Required for threshold finding protocols (i.e.,
    “ACTIVATION\_THRESHOLDS” and “BLOCK\_THRESHOLDS”).
    
      - “mode”: the value (String) is the “SearchAmplitudeIncrementMode”
        that tells the program how to change the initial upper and lower
        bounds for the binary search; the bounds are adjusted
        iteratively until the initial upper bound (i.e., “top”)
        activates/blocks and until the initial lower bound does not
        activate/block, before starting the binary search. Required.
        
          - As listed in Enums, known “SearchAmplitudeIncrementModes”
            include:
            
              - “ABSOLUTE\_INCREMENT”: If the current upper bound does
                not activate/block, increase the upper bound by a fixed
                “step” amount (e.g., 0.001 mA). If the lower bound
                activates/blocks, decrease the lower bound by a fixed
                “step” amount (e.g., 0.001 mA).
            
              - “PERCENT\_INCREMENT”: If the upper bound does not
                activate/block, increase the upper bound by a “step”
                percentage (e.g., 10 for 10%). If the lower bound
                activates/blocks, decrease the lower bound by a “step”
                percentage (e.g., 10 for 10%).
    
      - “top”: The value (Double) is the upper-bound stimulation
        amplitude first tested in a binary search for thresholds.
        Required.
    
      - “bottom”: The value (Double) is the lower-bound stimulation
        amplitude first tested in a binary search for thresholds.
        Required.
    
      - “step”: the value (Double) is the incremental increase/decrease
        of the upper/lower bound in the binary search. Required.
        
          - If “ABSOLUTE\_INCREMENT”, the value (Double, unit: mA) is an
            increment in milliamps.
        
          - If “PERCENT\_INCREMENT”, the value (Double, units: %) is a
            percentage (e.g., 10 is 10%).

<!-- end list -->

  - “termination\_criteria”: Required for threshold finding protocols
    (i.e., “ACTIVATION\_THRESHOLDS” and “BLOCK\_THRESHOLDS”).
    
      - “mode”: The value (String) is the “TerminationCriteriaMode” that
        tells the program when the upper and lower bound have converged
        on a solution of appropriate precision. Required.
        
          - As listed in Enums, known “TerminationCriteriaModes”
            include:
            
              - “ABSOLUTE\_DIFFERENCE”: If the upper bound and lower
                bound in the binary search are within a fixed
                “tolerance” amount (e.g., 0.001 mA), the upper bound
                value is threshold.
                
                  - “tolerance”: The value (Double) is the absolute
                    difference between upper and lower bound in the
                    binary search for finding threshold (unit: mA).
                    Required.
            
              - “PERCENT\_DIFFERENCE”: If the upper bound and lower
                bound in the binary search are within a relative
                “percent” amount (e.g., 1%), the upper bound value is
                threshold. This mode is generally recommended as the
                ABSOLUTE\_DIFFERENCE approach requires adjustment of the
                “tolerance” to be suitable for different threshold
                magnitudes.
                
                  - “percent”: The value (Double) is the percent
                    difference between upper and lower bound in the
                    binary search for finding threshold (e.g., 1 is 1%).
                    Required.

“supersampled\_bases”: Optional. Required only for either generating or
reusing super-sampled bases. This can be a memory efficient process by
eliminating the need for long-term storage of the bases/ COMSOL \*.mph
files. Control of “supersampled\_bases” belongs in ***Sim*** because the
(x,y)-fiber locations in the nerve are determined by ***Sim***. The
potentials are sampled densely along the length of the nerve at
(x,y)-fiber locations once so that in a future pipeline run different
fiber types can be simulated at the same location in the nerve cross
section without loading COMSOL files into memory.

  - “generate”: The value (Boolean) indicates if the program will create
    super-sampled fiber coordinates and super-sampled bases (i.e.,
    sampled potentials from COMSOL). Required only if generating
    ss\_bases/.

  - “use”: The value (Boolean) if true directs the program to
    interpolate the super-sampled bases to create the extracellular
    potential inputs for NEURON. If false, the program will sample along
    the length of the COMSOL FEM at the coordinates explicitly required
    by “fibers”. Required only if generating ss\_bases/.

  - “dz”: The value (Double, units: micrometer) is the spatial sampling
    of the super-sampled bases. Required only if generating ss\_bases/.

  - “source\_sim”: The value (Integer) is the ***Sim*** index that
    contains the super-sampled bases. If the user sets both “generate”
    and “use” to true, then the user should indicate the index of
    current ***Sim*** here. Required only if generating ss\_bases/.

<!-- end list -->

1.  Example:

{  
"n\_dimensions": 3,  
"active\_srcs": {  
  "CorTec300.json": \[\[1, -1\]\]  
},  
"fibers": {  
  "plot": false,  
  "mode": "MRG\_DISCRETE",  
  "xy\_trace\_buffer": 5.0,  
  "z\_parameters": {  
    "diameter": \[1, 2, 5.7, 7.3, 8.7, 10\],  
    "min": 0,  
    "max": 12500,  
    "offset": 0,  
    "seed": 123  
  },  
  "xy\_parameters": {  
    "mode": "UNIFORM\_DENSITY",

"top\_down": true,

"target\_density": 0.0005, // top\_down is true only  
    "minimum\_number": 1, // top\_down is true only

"target\_number": 50, // top\_down is false only  
    "maximum\_number": 100, // top\_down is false only  
     
    "seed": 123  
  }  
},  
"waveform": {

"plot": false,  
  "global": {  
    "dt": 0.001,  
    "on": 1,  
    "off": 49,  
    "stop": 50  
  },  
  "BIPHASIC\_PULSE\_TRAIN": {  
    "pulse\_width": 0.1,  
    "inter\_phase": 0,

"pulse\_repetition\_freq": 1,  
    "digits": 1  
  }  
},  
"intracellular\_stim": {  
  "times": {  
    "pw": 0,  
    "IntraStim\_PulseTrain\_delay": 0,

"IntraStim\_PulseTrain\_dur": 0  
  },  
  "pulse\_repetition\_freq": 0,  
  "amp": 0,  
  "ind": 2  
},  
"saving": {  
  "space": {

"vm": false,

"gating": false,

"times": \[0\],

},  
  "time": {

"vm": false,

"gating": false,

"istim": false,

"locs": \[0\]

}  
},  
"protocol": {  
  "mode": "ACTIVATION\_THRESHOLD",

"initSS": -200,

"dt\_initSS": 10,  
  "threshold": {  
    "value": -30,  
    "n\_min\_aps": 1,

"ap\_detect\_location": 0.9  
  },  
  "bounds\_search": {

"mode": "PERCENT\_INCREMENT",

"top": -0.1,  
    "bottom": -0.01,  
    "step": 10  
  },  
  "termination\_criteria": {  
    "mode": "PERCENT\_DIFFERENCE",  
    "percent": 1  
  }  
}

"supersampled\_bases": {  
  "generate": true,  
  "use": true,

"dz": 1,

"source\_sim": 1  
  }  
}

### query\_criteria.json

1.  Named file: config/user/query\_criteria/\<query criteria
    index\>.json

2.  Purpose: Used to guide the Query class’s searching algorithm in the
    run() and \_match() methods. This is used for pulling ***Sample***,
    ***Model***, or ***Sim*** indices for data analysis. The
    query\_criteria.json dictates if a given ***Sample***, ***Model***,
    or ***Sim*** fit the user’s restricted parameter values.

3.  Syntax

{

 "partial\_matches": Boolean,

 "include\_downstream": Boolean,

 "sample": { // can be empty, null, or omitted

 },

 "model": { // can be empty, null, or omitted

 },

 "sim": { // can be empty, null, or omitted

 },

 "indices": {

   "sample": null, Integer, or \[Integer, ...\],

   "model": null, Integer, or \[Integer, ...\],

   "sim": null, Integer, or \[Integer, ...\]

 }

}

1.  Properties:

“partial\_matches”: The value (Boolean) indicates whether Query should
return configuration indices for ***Sample***, ***Model***, or ***Sim***
that are a partial match (i.e., a subset of the parameters were found,
but not all).

“include\_downstream’: The value (Boolean) indicates whether Query
should return indices of downstream (***Sample*** \> ***Model*** \>
***Sim***) configurations that exist if match criteria are not provided
for them.

“sample”: The value is a JSON Object that mirrors the path to the
parameters of interest in ***Sample*** and their value(s).

“model”: The value is a JSON Object that mirrors the path to the
parameters of interest in ***Model*** and their value(s).

“sim”: The value is a JSON Object that mirrors the path to the
parameters of interest in ***Sim*** and their value(s).

“indices”: 

  - “sample”: The value (null, Integer, or \[Integer, …\]) for
    explicitly desired ***Sample*** indices

  - “model”: The value (null, Integer, or \[Integer, …\]) for explicitly
    desired ***Model*** indices

  - “sim”: The value (null, Integer, or \[Integer, …\]) for explicitly
    desired ***Sim*** indices

Note: you can have BOTH lists of desired ***Sample***, ***Model***, and
***Sim*** indices AND search criteria in one query\_criteria.json.

1.  Example

{

 "partial\_matches": true,

 "include\_downstream": true,

 "sample": {

   "sample": "Rat16-3"

 },

 "model": {

   "medium": {

     "proximal": {

       "length": \[1000, 2000\]

     }

   }

 },

 "sim": null,

 "indices": {

   "sample": null,

   "model": null,

   "sim": null

 }

}

### env.json

1.  Named file: config/system/env.json

2.  Purpose: The file contains key-value pairs for paths. The file can
    be automatically populated by running env\_setup.py. Note that we
    have prepended all of the keys in this file with “ASCENT” because
    these key-value pairs are directly stored as environment variables,
    so the “ASCENT” key distinguishes these pairs from other paths that
    may be present on your computer.

3.  Syntax: To declare this entity in config/system/env.json, use the
    following syntax:

{  
"ASCENT\_COMSOL\_PATH": String,  
"ASCENT\_JDK\_PATH": String,  
"ASCENT\_PROJECT\_PATH": String,  
"ASCENT\_NSIM\_EXPORT\_PATH": String  
}

1.  Properties:

“ASCENT\_COMSOL\_PATH”: The value (String) is the path for your local
COMSOL installation.

“ASCENT\_JDK\_PATH”: The value (String) is the path for your local Java
JDK installation.

“ASCENT\_PROJECT\_PATH”: The value (String) is the path for your local
ASCENT repository.

“ASCENT\_NSIM\_EXPORT\_PATH”: The value (String) is the path where the
pipeline will save NEURON simulation directories to submit.

1.  Example:

<!-- end list -->

  - Windows:

{

 "ASCENT\_COMSOL\_PATH": "C:\\\\Program
Files\\\\COMSOL\\\\COMSOL55\\\\Multiphysics",

 "ASCENT\_JDK\_PATH": "C:\\\\Program
Files\\\\Java\\\\jdk1.8.0\_221\\\\bin",

 "ASCENT\_PROJECT\_PATH": "D:\\\\Documents\\\\ascent",

 "ASCENT\_NSIM\_EXPORT\_PATH": "D:\\\\Documents\\\\ascent\\\\submit"

}

  - MacOS

{

 "ASCENT\_COMSOL\_PATH": "/Applications/COMSOL55/Multiphysics ",

 "ASCENT\_JDK\_PATH":
"/Library/Java/JavaVirtualMachines/jdk1.8.0\_221.jdk/Contents/Home/bin/",

 "ASCENT\_PROJECT\_PATH": "/Users/ericmusselman/Documents/ascent",

 "ASCENT\_NSIM\_EXPORT\_PATH":
"/Users/ericmusselman/Documents/ascent/submit"

}

### exceptions.json

1.  Named file: config/system/exceptions.json

2.  Purpose: The file contains a list of JSON Objects, one for each
    documented pipeline exception. Note that this file is a single large
    Array, so it is wrapped in square brackets, as opposed to all other
    JSON files, which are wrapped in curly braces.

3.  Syntax:  To declare this entity in config/system/env.json, use the
    following syntax:

\[

 {

   "code": Integer,

   "text": String,

   "source": String

 },

...

\]

1.  Properties:

“code”: The value (Integer) is an identifier that enables easy reference
to a specific exception using Exceptionable’s
self.throw(\<code\_index\>). This value must be unique because the
Exeptionable class uses this value to find any given exception. We
suggest that you increment the code with each successive exception (akin
to indexing), but any number will work as long as its value is unique.

“text”: The value (String) is a message to the user explaining why the
pipeline failed.

“source”: The value (String) is a message to the user telling them where
the error occurred.

1.  Example

\[

 {

   "code": 0,

   "text": "Invalid code (out of bounds, starting at index 1).",

   "source": "src.utils.Exceptionable"

 },

...

\]

### materials.json

1.  Named file: config/system/materials.json

2.  Purpose: Stores default material and tissue properties in the
    pipeline for use in the 3D FEM.

3.  Syntax: To declare this entity in config/system/materials.json, use
    the following syntax:

{

  "conductivities": {

    "endoneurium": { // example syntax for anisotropic medium

      "value": "anisotropic",

      "sigma\_x": String,

      "sigma\_y": String,

      "sigma\_z": String,

      "unit": "String"

    },

    "epineurium": { // example syntax for isotropic medium

      "value": "String",

      "unit": "String"

    }

  }

}

1.  Properties:

“\<material\>”: The value is a JSON Object containing the conductivity
value and units as Strings. Though using strings may seem odd for
storing conductivity values, we do this because we read them directly
into COMSOL to define materials, and COMSOL expects a string (which it
evaluates as expression).

  - “value”: The conductivity of the material (if not “anisotropic”, the
    value must be in units S/m). If the value is “anisotropic”, the
    system is expecting additional keys for the values in each Cartesian
    direction:
    
      - “sigma\_x”: The value (String) is the conductivity in the
        x-direction (unit: S/m)
    
      - “sigma\_y”: The value (String) is the conductivity in the
        y-direction (unit: S/m)
    
      - “sigma\_z”:  The value (String) is the conductivity in the
        z-direction (unit: S/m)

  - “unit”: The unit of the associated conductivity in square brackets
    (must be “\[S/m\]”)

<!-- end list -->

1.  Example

<!-- end list -->

  - See: config/system/materials.json to see all built-in material
    definitions, which the user may add to.

{

  "conductivities": {

    "endoneurium": {

      "value": "anisotropic",

      "sigma\_x": "1/6",

      "sigma\_y": "1/6",

      "sigma\_z": "1/1.75",

      "unit": "\[S/m\]"

    },

    "epineurium": {

      "value": "1/6.3",

      "unit": "\[S/m\]"

    }

  }

}

Note: Perineurium can be represented in the pipeline as either a meshed
domain with a finite thickness or as a thin layer approximation, but the
conductivity value used for either method is defined in materials.json
unless the “PerineuriumResistivityMode” is “MANUAL” and the conductivity
is defined explicitly in ***Model***.

### ci\_peri\_thickness.json

1.  Named file: config/system/ci\_peri\_thickness.json

2.  Purpose: The file stores “PerineuriumThicknessMode” definitions that
    are referenced in sample.json (“ci\_perineurium\_thickness”) for
    assigning perineurium thickness values to fascicles for a mask of
    inners if “ci\_perineurium\_thickness” is not specified as MEASURED.
    The calculated thickness may be explicitly built in the FEM geometry
    and meshed (i.e., if “use\_ci” in ***Model*** is false) or may only
    be used for calculating the contact impedance if modeling the
    perineurium with a thin layer approximation.

3.  Syntax:

{  
"ci\_perineurium\_thickness\_parameters": {  
  "GRINBERG\_2008": {  
    "a": Double,  
    "b": Double  
  },  
  ...  
}

1.  Properties:

“\<PerineuriumThicknessMode\>”: JSON Object that contains key-value
pairs defining the relationship between fascicle diameter (micrometers)
and perineurium thickness. Required.

  - “a”: Value (Double, units: µm/µm) as in thickness = a\*x + b

  - “b”: Value (Double, units: µm/µm) as in thickness = a\*x + b

<!-- end list -->

1.  Example:

<!-- end list -->

  - See: config/system/ci\_peri\_thickness.json to see all built-in
    PerineuriumThicknessMode relationships.

### mesh\_dependent\_model.json

1.  Named file: config/system/mesh\_dependent\_model.json

2.  Purpose: This file is not to be changed unless a user adds new
    parameters to ***Model***. The use of this file happens behind the
    scenes. The file informs the ModelSearcher class if two model
    configurations constitute a mesh match (i.e., that the mesh from a
    previously solved and identical model can be recycled). Note that if
    you modify the structure of model.json, the pipeline expects this
    file’s structure to be changed as well. If the Boolean for a
    parameter is true, then the parameter values between two
    ***Models*** must be identical. If the Boolean for a parameter is
    false, then the parameter values between the two ***Models*** can be
    different and still constitute a mesh match. The process of
    identifying mesh matches is automated and is only performed if the
    “recycle\_meshes” parameter in ***Run*** is true.

3.  Syntax: To declare this entity in
    config/system/mesh\_dependent\_model.json, use the following syntax:

<!-- end list -->

  - The same key-value structure pair as in ***Model***, but the values
    are of type Boolean
    
      - true: The parameter values between the two ***Model***
        configurations must be identical
    
      - false: The parameter values between the two ***Model***
        configurations can be different

<!-- end list -->

1.  Properties:

See: model.json

1.  Example:

See: config/system/mesh\_dependent\_model.json

  - Note: The user should not need to change this file unless adding new
    parameters to ***Model*** for expanded/modified pipeline
    functionality.

## Implementation of NEURON Fiber Models

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

### Myelinated Fiber Models

The CreateAxon\_Myel.hoc file is loaded in Wrapper.hoc if the user
chooses either “MRG\_DISCRETE” or “MRG\_INTERPOLATION”. The length of
each section in NEURON varies depending on both the diameter and the
“FiberGeometry” mode chosen in ***Sim***.

#### MRG Discrete Diameter (as previously published)

The “FiberGeometry” mode “MRG\_DISCRETE” in ***Sim*** instructs the
program to simulate a double cable structure for mammalian myelinated
fibers (*19*, *42*). In the pipeline, we refer to this model as
“MRG\_DISCRETE” since the model’s geometric parameters were originally
published for a *discrete* list of fiber diameters: 1, 2, 5.7, 7.3, 8.7,
10, 11.5, 12.8, 14.0, 15.0, and 16.0 μm. Since the MRG fiber model has
distinct geometric dimensions for each fiber diameter, the parameters
are stored in config/system/fiber\_z.json as lists in the
“MRG\_DISCRETE” JSON Object, where a value’s index corresponds to
the index of the discrete diameter in “diameters”. The parameters are
used by the Fiberset class to create fibersets/ (i.e., coordinates to
probe potentials/ from COMSOL) for MRG fibers.

#### MRG Interpolated Diameters

The “FiberGeometry” mode “MRG\_INTERPOLATION” in ***Sim*** instructs the
program to simulate a double cable structure for mammalian myelinated
fibers for any diameter fiber between 2 and 16 µm (throws an error if
not in this range) by using an *interpolation* over the originally
published fiber geometries (*19*, *42*). In the pipeline, we refer to
this model as “MRG\_INTERPOLATION” since it enables the user to simulate
any fiber diameter between the originally published diameters.

The parameters in the “MRG\_INTERPOLATION” JSON Object in
config/system/fiber\_z.json are used by the Fiberset class to create
fibersets/ (i.e., coordinates at which to sample potentials/ from
COMSOL) for interpolated MRG fibers. Since the parameter values relate
to fiber “diameter” as a continuous variable, the expressions for all
the dimensions that change with fiber diameter are stored as a String
that is computed using Python’s built-in “eval()” function.

We compared fiber activation thresholds between the originally published
MRG fiber models and the interpolated MRG ultrastructure (evaluated at
the original diameters) at a single location in a rat cervical vagus
nerve stimulated with the bipolar Purdue cuff. Each fiber was placed at
the centroid of the best-fit ellipse of the monofascicular nerve sample.
The waveform was a single biphasic pulse using
“BIPHASIC\_PULSE\_TRAIN\_Q\_BALANCED\_UNEVEN\_PW” with 100 µs for the
first phase, 100 µs interphase (0 mA), and 400 µs for the second phase
(cathodic/anodic at one contact and anodic/cathodic at the other
contact). The thresholds between the originally published models and the
interpolation of the MRG fiber diameters are compared in **Fig. S12**.
The threshold values were determined using a binary search until the
upper and lower bound stimulation amplitudes were within 1%.

### Unmyelinated Fiber Models

The pipeline includes several unmyelinated (i.e., C-fiber) models
(*43*–*45*). Users should be aware of the “delta\_zs” parameter that
they are using in config/system/fiber\_z.json, which controls the
spatial discretization of the fiber (i.e., the length of each section).

## Defining and Assigning Materials in COMSOL

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Materials are defined in the COMSOL “Materials” node for each material
“function” indicated in the “preset” cuff configuration file (i.e.,
cuff “insulator”, contact “conductor”, contact “recess”, and cuff
“fill”) and nerve domain (i.e., endoneurium, perineurium,
epineurium). Material properties for each function are assigned in
***Model*’s** “conductivities” JSON Object by either referencing
materials in the default materials library
(**config/system/materials.json**) by name, or with explicit definitions
of a materials name and conductivity as a JSON Object.

### ModelWrapper.addMaterialDefinitions()

The user is unlikely to interface directly with the
addMaterialDefinitions() method in Java as it operates behind the
scenes. The method takes an input of a list of strings containing the
material functions (i.e., endoneurium, perineurium, epineurium, cuff
“fill”, cuff “insulator”, contact “conductor”, and contact “recess”),
***Model***, and a COMSOL ModelParamGroup for containing the material
properties as a COMSOL “Parameters Group” under COMSOL’s “Global
Definitions”. The method then loops over all material functions, creates
a new material if it does not yet exist as “mat\<\#\>” using Part’s
defineMaterial() method, and adds the identifier (e.g., “mat1”) to the
IdentifierManager.

### Part.defineMaterial()

The user is unlikely to interface directly with the defineMaterial()
method in Java as it operates behind the scenes to add a new material to
the COMSOL “Materials” node under “Global Definitions”. The method takes
inputs of the material’s identifier in COMSOL (e.g., “mat1”), function
(e.g., cuff “fill”), ***Model***, a library of predefined materials
(e.g., materials.json), a ModelWrapper instance, and the COMSOL
ModelParamGroup for material conductivities. The defineMaterial() method
uses materials present in ***Model’s*** “conductivities” JSON Object to
assign to each material function in the COMSOL model (e.g., insulator,
conductor, fill, endoneurium, perineurium, epineurium, or medium). The
material value for a function key in ***Model*** is either a string for
a pre-defined material in materials.json, or a JSON Object (containing
unit, label, and value) for a custom material. Assigning material
conductivities to material functions in this manner enables control for
a user to reference a pre-defined material or explicitly link a custom
material to a COMSOL model. In either the case of a predefined material
in materials.json or custom material in ***Model***, if the material is
anisotropic, the material value is assigned a string “anisotropic” which
tells the program to look for independent “sigma\_x”, “sigma\_y”, and
“sigma\_z” values in the material JSON Object.

### ModelWrapper.addCuffPartMaterialAssignment()

The user is unlikely to interface directly with the
addCuffPartMaterialAssignment() method in Java as it operates behind the
scenes. The method loads in a cuff part primitive’s labels from its
IdentifierManager. The method loops over the list of material JSON
Objects in the “preset” cuff configuration file. For each material
function in the “preset” cuff configuration file, the method creates a
COMSOL Material Link to assign a previously defined selection in a cuff
part instance to a defined material.

### ModelWrapper.addCuffPartMaterialAssignments()

The user is unlikely to interface directly with the
addCuffMaterialAssignments() method in Java as it operates behind the
scenes. The method loops through all part instances in the cuff
configuration file, which is linked to ***Model*** by a string of its
file name under the “preset” key, and calls the
addCuffMaterialAssignment() method for each part instance. As described
in addCuffPartMaterialAssignment() above, a material is connected to the
selection within the part primitive by its label. In COMSOL, material
links appear in the “Materials” node. COMSOL assigns the material links
in the order of the part instances defined in the “preset” cuff
configuration file, which is important since material links overwrite
previous domain assignments. For this reason, it is important to list
part instances in “preset” cuff files in a nested order (i.e., the
outermost domains first, knowing that domains nested in space within
them will overwrite earlier domain assignments).

### Adding and Assigning Default Material Properties

Default material properties defined in **config/system/materials.json**
are listed in **Table S3**. To accommodate automation of
frequency-dependent material properties (for a single frequency, i.e.,
sinusoid), parameters for material conductivity that are dependent on
the stimulation frequency are calculated in Runner’s
compute\_electrical\_parameters() method and saved to ***Model*** before
the handoff() method is called. Our pipeline supports calculation of the
frequency-dependent conductivity of the perineurium based on
measurements from the frog sciatic nerve **(*47*)** using the
rho\_weerasuriya() method in the Python Waveform class. See Fig. 5 for
identification of tissue types in a compound nerve cross section (i.e.,
epineurium, perineurium, endoneurium).

## Definition of Perineurium

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The perineurium is a thin highly resistive layer of connective tissue
and has a profound impact on thresholds of activation and block. Our
previous modeling work demonstrates that representing the perineurium
with a thin layer approximation (Rm = rho\*peri\_thk), rather than as a
thinly meshed domain, reduces mesh complexity and is a reasonable
approximation (*36*). Therefore, perineurium can be modeled with a thin
layer approximation (except with “peanut” fascicles; see an example in
Fig. 5), termed “contact impedance” in COMSOL (if ***Model’s***
“use\_ci” parameter is true), which relates the normal component of
the current density through the surface
(\(\overset{⃑}{n} \cdot \overset{⃑}{J_{1}}\)) to the drop in electric
potentials (\(V_{1} - V_{2}\)) and the sheet resistance (\(\rho_{s}\)):

\[\overset{⃑}{n} \cdot \overset{⃑}{J_{1}} = \ \frac{1}{\rho_{s}}\left( V_{1} - V_{2} \right)\]

The sheet resistance (\(\rho_{s}\)) is defined as the sheet thickness
(\(d_{s}\)) divided by the material bulk conductivity (\(\sigma_{s}\)):

\[\rho_{s} = \ \frac{d_{s}}{\sigma_{s}}\]

The “rho\_perineurium” parameter in ***Model*** can take either of two
modes:

  - “RHO\_WEERASURIYA”: Conductivity value changes the perineurium
    conductivity value for the frequency of electrical stimulation (for
    a single value, not a spectrum, defined in ***Model*** as
    “frequency”) and temperature (using a Q10 adjustment, defined in
    ***Model*** as “temperature”) based on measurements of frog sciatic
    perineurium (*36*, *47*). The equation is defined in
    src/core/Waveform.py in the rho\_weerasuriya() method.

  - “MANUAL”: Conductivity value assigned to the perineurium is as
    explicitly defined in either materials.json or ***Model*** without
    any corrections for temperature or frequency.

## Data Analysis Tools

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

### Python Query Class

The general usage of Query is as follows:

1.  In the context of a Python script, the user specifies the search
    criteria (think of these as “keywords” that filter your data) in the
    form of a JSON configuration file (see query\_criteria.json).

2.  These search criteria are used to construct a Query object, and the
    search for matching ***Sample***, ***Model***, and ***Sim***
    configurations is performed using the method run().

3.  The search results are in the form of a hierarchy of ***Sample***,
    ***Model***, and ***Sim*** indices, which can be accessed using the
    summary() method.

Using this “summary” of results, the user is then able to use various
convenience methods provided by the Query class to build paths to
arbitrary points in the data file structure as well as load saved Python
objects (e.g., Sample and Simulation class instances).

The Query class’s initializer takes one argument: a dictionary in the
appropriate structure for query criteria *or* a string value containing
the path (relative to the pipeline repository root) to the desired JSON
configuration with the criteria. Put concisely, a user may filter
results either manually by using known indices or automatically by using
parameters as they would be found in the main configuration files. It is
***extremely important*** to note that the Query class must be
initialized with the working directory set to the root of the pipeline
repository (i.e., sys.path.append(ASCENT\_PROJECT\_PATH) in your
script). Failure to set the working directory correctly will break the
initialization step of the Query class.

After initialization, the search can be performed by calling Query’s
run() method. This method recursively dives into the data file structure
of the pipeline searching for configurations (i.e., ***Sample***,
***Model***, and/or ***Sim***) that satisfy query\_criteria.json. Once
run() has been called, the results can be fetched using the summary()
accessor method. In addition, the user may pass in a file path to
excel\_output() to generate an Excel sheet summarizing the Query
results.

Query also has methods for accessing configurations and Python objects
within the **samples/** directory based on a list of ***Sample***,
***Model***, or ***Sim*** indices. The build\_path() method returns the
path of the configuration or object for the provided indices. Similarly,
the get\_config() and get\_object() methods return the configuration
dictionary or saved Python object (using the Pickle package),
respectively, for a list of configuration indices. These tools allow for
convenient looping through the data associated with search criteria.

In addition, we have included a few data analysis methods in the Query
class: heatmaps(), barcharts\_compare\_models(), and
barcharts\_compare\_samples(). Since individual use cases for data
analysis can differ greatly, these methods are not considered “core”
functionality and can instead be treated as examples for how one might
use the Query class. That being said, example uses of these Query
convenience methods are included in examples/analysis/.

  - plot\_sample.py

  - plot\_fiberset.py

  - plot\_waveform.py

### Video Generation for NEURON State Variables

In examples/analysis/ we provide a script, plot\_video.py, that creates
an animation of saved state variables as a function of space and time
(e.g., transmembrane potentials, MRG gating parameters). The user can
plot n\_sim data saved in a data/output/ folder by referencing indices
for ***Sample***, ***Model***, ***Sim***, inner, fiber, and n\_sim. The
user may save the animation as either a \*.mp4 or \*.gif file to the
data/output/ folder.

The plot\_video.py script is useful for determining necessary simulation
durations (e.g., the time required for an action potential to propagate
the length of the fiber) to avoid running unnecessarily long
simulations. Furthermore, the script is useful for observing onset
response to kilohertz frequency block, which is important for
determining the appropriate duration of time to allow for the fiber
onset response to complete.

Users need to determine an appropriate number of points along the fiber
to record state variables. Users have the option to either record state
variables at all Nodes of Ranvier (myelinated fibers) or segments
(unmyelinated fibers), or at discrete locations along the length of the
fiber.

## Convergence Analysis Example\*

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

\*Note: The following convergence analysis was performed for a rat
cervical vagus nerve and is provided as an illustrative example.

The outer boundaries of the model (assigned to electrical ground) were
initially set to dimensions that are known to be excessively large in
both length (100 mm) and radius (20 mm) (**Fig. S13**). For testing of
convergence of the model length and diameter, we carefully controlled
the mesh parameters such that any changes in the threshold to excite
model nerve fibers positioned in the finite element model are attributed
to changes in model dimensions and not to a change in mesh density.
First, we used an excessive number of domain mesh elements. Second, to
maintain consistent meshing in the area of interest despite a change in
geometry of the outer boundary of the model, the proximal region of the
model surrounding the nerve and electrode (i.e., “proximal”, which is
the full length of the nerve) was assigned its own mesh entirely
independent from the outer boundary region (i.e., “distal”).

For different model sizes and mesh densities, we determined excitation
thresholds for 100 randomly placed 2 µm diameter myelinated model axons
in the nerve. First, with the radius of the model held constant at 20
mm, we halved the length of the model until there was a change in
threshold of greater than 2% compared to the 100 mm-long model. The
resulting length of the model was chosen to be 6.25 mm, as the next
shortest length (3.125 mm) had at least one fiber with a threshold
change of 15%, which was above our tolerance of 2%. Second, with the
length of the model held constant at 6.25 mm, the radius of the model
was halved until there was a change in threshold of greater than 2%
compared to the 20 mm-radius model. The resulting radius of the model
was chosen to be 1.25 mm. The radius of the model could not be reduced
further without interfering with the electrode geometry. We then reduced
the number of mesh elements until there was a 2% change in thresholds
for activation of model nerve fibers. Meshing parameters that resulted
in \~273,000 domain elements for the 1.25 mm radius and 6.25 mm length
model were chosen for further studies.

Lastly, the length was again converged with 10 µm diameter myelinated
model axons using the previously found model radius and mesh density to
ensure that the model length incorporated a sufficient number of nodes
of Ranvier for convergence of threshold for all native fiber diameters.
A conservative estimate for the largest myelinated fiber diameter found
in the cervical level of a rat vagus nerve is 10 µm (*48*). The largest
diameter nerve fiber native to this region is of interest in our
convergence studies because it will have the fewest number of nodes per
unit length (based on INL=100\*D). We found that the FEM length needed
to be longer for 10 µm diameter myelinated fibers (12.5 mm) than 2 µm
diameter myelinated fibers (6.25 mm).

##  Installation

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

### Installing Commercial Software

First, these commercial software packages must be manually installed:

  - *[Python 3.7](https://www.python.org/downloads/) (or later; choose
    32/64 bit depending on operating system; if not using Miniconda,
    check “add Python to PATH”)*
    
      - If you already have Python added to your PATH and that
        installation is version 3.7 or later, there is no need to
        reinstall Python, and you may use your own preferred Python
        environment rather than Miniconda. Otherwise, we recommend that
        you install Miniconda and select the “add to path” option**.**
    
      - <https://www.python.org/downloads/>

  - [Java SE Development Kit 8
    (1.8)](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html)
    (need to register for a free account)
    
      - <https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html>

  - [COMSOL 5.5](https://www.comsol.com/product-download/5.5) (requires
    purchase of license; only base package needed, which includes the
    COMSOL Java API)
    
      - Once COMSOL 5.5 is installed, alter ‘File System Access’
        permissions via  *Preferences → Security → Methods and Java
        Libraries → File System Access → All Files*.
    
      - <https://www.comsol.com/product-download/5.5>

  - [NEURON 7.6](https://neuron.yale.edu/ftp/neuron/versions/v7.6/)
    (version 7.7 has since been released, but compatibility has yet to
    be confirmed; choose appropriate installer depending on operating
    system; install auxiliary software as prompted by NEURON installer)
    
      - <https://neuron.yale.edu/ftp/neuron/versions/v7.6/>

In this stage of development, all programs/commands are run from a
command line environment on both MacOS/Linux and Windows operating
systems (Bash terminal for MacOS/Linux, Powershell for Windows). For
users less familiar with this environment and for the quickest setup, it
is suggested that the user install the package management system
[Miniconda](https://docs.conda.io/en/latest/miniconda.html)
(<https://docs.conda.io/en/latest/miniconda.html>) (if using MacOS,
choose .pkg for ease of use).

If using MacOS to run local NEURON simulations, it may be necessary to
install the Xcode Command Line Tools via xcode-select --install, as well
as [Xquartz](https://www.xquartz.org/releases/XQuartz-2.7.11.html)
(<https://www.xquartz.org/releases/XQuartz-2.7.11.html>).

Users must also download a text editor or integrated development
environment (IDE) of their choosing to view/edit code (e.g., [Visual
Studio Code](https://code.visualstudio.com/)
(<https://code.visualstudio.com/>), [IntelliJ
IDEA](https://www.jetbrains.com/idea/download/)
(<https://www.jetbrains.com/idea/download/>)). If users would like to
have autocomplete functionality in the IDE of their choice, they must
add both the path to the COMSOL installation ending in plugins as well
as the path \<ASCENT\_PROJECT\_PATH\>/bin/json-20190722.jar to the list
of available libraries (usually from within the IDE’s project settings).

###  Installing SPARC ASCENT Pipeline

1.  First, download or clone the ASCENT pipeline from
    [GitLab](https://gitlab.oit.duke.edu/wmglab/ascent)
    (<https://gitlab.oit.duke.edu/wmglab/ascent>) to a desired location
    that will be referenced in step 3. Downloading is a much simpler
    process than cloning via Git, but does not easily allow for you to
    get the most recent updates/bug fixes, nor does it allow you to
    suggest new features/changes. If you are interested in either of
    these features, you should clone via Git rather than downloading.
    
      - Downloading:
        
        1.  Click the download button on GitLab (![](media/image2.png))
            and choose the location to which you would like to save.
            Note that you will need to extract the files, as they will
            be downloaded in a compressed format. When presented with a
            choice of compression format, “.zip” is a safe choice that
            most computers will be able to extract.
    
      - Cloning via Git:
        
        1.  You must first have an account with GitLab, and if you have
            been granted special permissions to the code repository, you
            *must* use the email address to which those permissions were
            granted.
        
        2.  If you have not already done so, add an SSH key to your
            account (see instructions for
            [GitLab](https://docs.gitlab.com/ee/ssh/)
            (<https://docs.gitlab.com/ee/ssh/>)). This is a required
            standard authentication method.
        
        3.  In a Miniconda command line environment, navigate to the
            location to where you would like to clone the code
            repository (see instructions for navigating the file system
            from the command line for [Mac or
            Linux](https://www.redhat.com/sysadmin/navigating-linux-filesystem)
            (<https://www.redhat.com/sysadmin/navigating-linux-filesystem>)
            and <span class="underline"> </span>
            [Windows](https://blogs.umass.edu/Techbytes/2014/11/14/file-navigation-with-windows-command-prompt/)
            (<https://blogs.umass.edu/Techbytes/2014/11/14/file-navigation-with-windows-command-prompt/>)).
        
        4.  Clone the repository (see instructions for
            [GitLab](https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html)
            (<https://docs.gitlab.com/ee/gitlab-basics/start-using-git.html>)).
        
        5.  For more information on using Git, check out the [official
            documentation](https://git-scm.com/doc)
            (<https://git-scm.com/doc>).

2.  Next, install the Python dependencies:
    
      - Windows: Open the Miniconda Powershell Prompt from the Windows
        Start Menu as Administrator, and use cd to navigate to the root
        directory of the pipeline. Then, run “python run install”.
    
      - MacOS/Linux: Open a terminal window and use cd to navigate to
        the root directory of the pipeline. Then, run “python run
        install”.

> After confirming that you are in the correct directory, the script
> will install the required Python packages: Pillow (*49*), NumPy
> (*32*), Shapely (*50*), Matplotlib **(*51*)**, PyClipper (*52*),
> pygame (*53*), QuantiPhy **(*54*)**, OpenCV (*55*), PyMunk (*56*), and
> SciPy **(*31*)**, pandas (*57*), and OpenPyXL (*58*). It is crucial
> that all of the packages are installed successfully (check for
> “successfully installed” for each package). The installation script
> will also create a shortcut to the newly configured ASCENT Conda
> “environment” on your project path, which can be used for running
> the pipeline.

3.  Then, configure the environment variables. This step may be
    completed either manually or automatically (preferred), both of
    which are described below.
    
      - <span class="underline">Manual setup</span>: Copy the file
        config/templates/env.json into config/system/env.json (new
        file). This file holds important paths for software used by the
        pipeline (see env.json). Then, edit each of the four values as
        specified below. Use “\\\\” in Windows and “/” in MacOS/Linux
        operating systems. Note that the file separators are *operating
        system dependent*, so even if you installed in step 2 with
        Unix-like command environment on a Windows machine (e.g., using
        [Git Bash](https://gitforwindows.org/)
        (<https://gitforwindows.org/>),
        [Cygwin](https://www.cygwin.com/) (<https://www.cygwin.com/>),
        or a VM with [Ubuntu](https://ubuntu.com/)
        (<https://ubuntu.com/>)), you will still need to choose the
        proper file separator for Windows, i.e., “\\\\”). See example
        env.json files for both MacOS and Windows.
        
          - ASCENT\_COMSOL\_PATH: Path to the COMSOL installation,
            ending in the directory name “Multiphysics”, as seen in the
            template.
        
          - ASCENT\_JDK\_PATH: Path to the JDK 1.8 installation, ending
            in “bin”, as seen in the template. Hint: This is the correct
            path if the directory contains many executables (for
            Windows: java.exe, etc.; MacOS/Linux: java, etc.).
        
          - ASCENT\_PROJECT\_PATH: Path to the root directory of the
            pipeline, as chosen for step 1.
        
          - ASCENT\_NSIM\_EXPORT\_PATH: Path to the export location for
            NEURON “simulation” directories. This path only depends on
            the user’s desired file system organization.
    
    <!-- end list -->
    
      - <span class="underline">Automatic setup</span>: Upon the
        initiation of your first run, you will be prompted to enter the
        above four paths if you did not choose to complete the manual
        setup. Enter them as prompted, following the guidelines detailed
        above. Note that you may at any time update paths with “python
        run env\_setup” to rewrite this file if the information should
        change.

4.  The first time you run the pipeline, you must open the COMSOL Server
    and log in with a username and password of your choosing (arbitrary
    and not needed thereafter). This can be done by navigating to the
    bin/ directory in the COMSOL installation and running
    “comsolmphserver” (Windows) or “./comsol server” (MacOS/Linux).

##  *ASCENT Data Hierarchy*

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Each execution of the ASCENT pipeline requires a ***Run*** JavaScript
Object Notation (JSON) configuration file (\<run\_index\>.json) that
contains indices for a user-defined set of JSON files. Specifically, a
JSON file is defined for each hierarchical domain of information: (1)
***Sample***: for processing segmented two-dimensional transverse
cross-sectional geometry of a nerve sample, (2) ***Model*** (COMSOL
parameters): for defining and solving three-dimensional FEM, including
geometry of nerve, cuff, and medium, spatial discretization (i.e.,
mesh), materials, boundary conditions, and physics, and (3) ***Sim***
(NEURON parameters): for defining fiber models, stimulation waveforms,
amplitudes, and durations, intracellular test pulses (for example, when
seeking to determine block thresholds), parameters for the binary search
protocol and termination criteria for thresholds, and flags to save
state variables. These configurations are organized hierarchically such
that ***Sample*** does not depend on ***Model*** or ***Sim***, and
***Model*** does not depend on ***Sim***; thus, changes in ***Sim*** do
not require changes in ***Model*** or ***Sample***, and changes in
***Model*** do not require changes in ***Sample.***

###  Batching and Sweeping of Parameters

ASCENT enables the user to batch rapidly simulations to sweep cuff
electrode placement on the nerve, material properties, stimulation
parameters, and fiber types. The first process of ASCENT prepares
ready-to-submit NEURON simulations to model response of fibers to
extracellular stimulation. The second process of ASCENT uses Python to
batch NEURON jobs to a personal computer or compute cluster to simulate
fiber response to extracellular stimulation. Each task submitted to a
CPU simulates the response of a single fiber to either a set of finite
amplitudes or a binary search for threshold of activation or block,
therefore creating an “embarrassingly parallel” workload.

Groups of fibers from the same ***Sample***, ***Model***, ***Sim***,
waveform, contact weight (i.e., “src\_weights” in ***Sim***), and
fiberset (i.e., a group of fibers with the same geometry and channels
and occupy different (x,y)-locations in the nerve cross section) are
organized in the same n\_sim/ directory.

A ***Run*** creates simulations for a single ***Sample*** and all pairs
of listed ***Model(s)*** and ***Sim(s)***. A user can pass a list of
***Run*** configurations in a single system call with “python run
pipeline \<run\_indices\>” to simulate multiple ***Sample***
configurations in the same system call.

***Sample*** and ***Model*** cannot take lists of parameters. Rather, if
the user would like to assess the impact of ranges of parameters for
***Sample*** or ***Model***, they must create additional ***Sample***
and ***Model*** configuration files for each parameter value.

***Sim*** can contain lists of parameters in “active\_srcs” (i.e., cuff
electrode contact weightings), “fibers”, “waveform”, and
“supersampled\_bases”.

##  Enums

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

In the Python portions of the pipeline we use
[Enums](https://docs.python.org/3/library/enum.html)
(<https://docs.python.org/3/library/enum.html>) which are “… a set of
symbolic names (members) bound to unique, constant values. Within an
enumeration, the members can be compared by identity, and the
enumeration itself can be iterated over.” Enums improve code readability
and are useful when a parameter can only assume one value from a set of
possible values.

We store our Enums in src/utils/enums.py. While programming in Python,
Enums are used to make interfacing with our JSON parameter input and
storage files easier. We recommend that as users expand upon ASCENT’s
functionality that they continue to use Enums, adding to existing
classes or creating new classes when appropriate.

##  JSON Configuration Files

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

We store parameters in JSON configuration files because the JSON format
is accessible, readable, and well-documented for metadata interchange.
The configuration files inform the pipeline in its operations and
provide a traceable history of the parameters used to generate data.

For each JSON file, we provide a brief overview, a statement of where
the file must be placed in the directory structure, and a description of
its contents. Though JSON does not allow comments, users may want to add
notes to a JSON file (e.g., to remember what a ***Sample***,
***Model***, or ***Sim*** file was used to accomplish). The user can
simply add a key to the JSON file that is not in use (e.g., “notes”) and
provide a value (String) with a message.

###  User Configuration Files

#### run.json

The **run.json** file is passed to *pipeline.py* to instruct the program
which ***Sample***, ***Model(s)***, and ***Sim(s)*** to run. All
**run.json** files are stored in the **config/user/runs/** directory.
Since each ***Sample***, ***Model***, and ***Sim*** is indexed, their
indices are used as the identifying values in **run.json**.
Additionally, the file contains break points that enable the user to
terminate the pipeline at intermediate processes, flags for user control
over which COMSOL files are saved, flags to selectively build a
“debug\_geom.mph” file of just the nerve or cuff electrode, and flags
to recycle previous meshes where appropriate. Lastly, the **run.json**
file reports which ***Model*** indices were generated successfully in
COMSOL and indicates if the user is submitting the NEURON jobs to a
SLURM cluster or locally.

#### sample.json

An example ***Sample*** configuration file is stored in
**config/templates/** for users to reference when defining their own
input nerve morphology from histology or from the mock nerve morphology
generator. A user’s **sample.json** file is saved in the
**samples/\<sample\_index\>/** directory. The file contains information
about the sample’s properties and how to process the nerve morphology
before placing the nerve in a cuff electrode. The pipeline’s processes
informed by ***Sample*** output the Python object ***sample.obj***.

The information in ***Sample*** must parallel how the sample morphology
binary images are saved on the user’s machine (sample name, path to the
sample, optional path to the corresponding **map.json**). The user must
define the “mask\_input” parameter in ***Sample*** to indicate which set
of input masks will be used. ***Sample*** also contains parameters that
determine how the morphology is processed before being represented in
the FEM such as shrinkage correction (“shrinkage”), required minimum
fascicle separation (“boundary\_separation”), presence of epineurium
(“nerve”), perineurium thickness (“ci\_perineurium\_thickness”),
deformation method (“deform”), reshaped nerve profile
(“reshape\_nerve”), and parameters for specifying CAD geometry input
file formats for nerve morphology (“write”). ***Sample*** also contains
information about the binary image of the scale bar (i.e.,
“scale\_bar\_length”).

The value of the “ci\_perineurium\_thickness” in ***Sample refers to a
JSON Object in config/system/ci\_peri\_thickness.json that contains
coefficients for linear relationships between inner diameter and
perineurium thickness (i.e., thk<sub>peri,inner</sub> =
a\*(diameter<sub>inner</sub>) + b). In ci\_peri\_thickness.json, we
provided a “PerineuriumThicknessMode” named “GRINBERG\_2008”, which
defines perineurium thickness as 3% of inner diameter*** *(46)**, and
relationships for human, pig, and rat vagus nerve perineurium thickness
(i.e., “HUMAN\_VN\_INHOUSE\_200601”, “PIG\_VN\_INHOUSE\_200523”, and
“RAT\_VN\_INHOUSE\_200601”) (30). As additional vagus nerve
morphometry data become available, users may define perineurium
thickness with new models by adding the coefficients to this JSON
file.***

#### mock\_sample.json

The mock\_sample.json file, which is stored in the file structure in
**config/user/mock\_samples/\<mock\_sample\_index\>/,** is used to
define binary segmented images that serve as inputs to the pipeline. In
the “populate” JSON Object, the user must define the “PopulateMode”
(e.g., EXPLICIT, TRUNCNORM, UNIFORM defined by the “mode” parameter),
which defines the process by which the nerve morphology is defined in
the MockSample Python class. Each “PopulateMode” requires a certain set
of parameters to define the nerve and to define and place the fascicles;
the set of parameters for each “PopulateMode” are defined in
config/templates/mock\_sample\_params\_all\_modes.json.

Probabilistic “PopulateModes” (i.e., TRUNCNORM, UNIFORM) populate an
elliptical nerve with elliptical fascicles of diameter and eccentricity
defined by a statistical distribution. Since the nerve morphology
parameters are defined probabilistically, a “seed” parameter is required
for the random number generator to enable reproducibility. The fascicles
are placed in order of decreasing diameter at randomly chosen locations
within the nerve using a disk point picking method; the fascicles are
placed at a rotational orientation randomly chosen from
0-360<sup>o</sup>. If a fascicle is placed in the nerve without
maintaining a user-defined “min\_fascicle\_separation” distance from the
other fascicles and the nerve, another randomly chosen point within the
nerve is chosen until either a location that preserves a minimum
separation is achieved or the program exceeds a maximum number of
attempts (“max\_attempt\_iter”).

The **EXPLICIT** “PopulateMode” populates an elliptical nerve with
elliptical fascicles of user-defined sizes, locations, and rotations.
The program validates that the defined fascicle ellipses are at least
“min\_fascicle\_separation” distance apart; otherwise, if the
conditions are not met, the program throws an error.

#### model.json

An example ***Model*** configuration file is stored in
**config/templates/** for users to reference when creating their own
FEMs. As such, **model.json**, which is stored in the file structure in
**samples/\<sample\_index\>/models/\<model\_index\>/**, contains
information to define an FEM uniquely. ***Model*** defines the cuff
electrode geometry and positioning, the simulated environment (e.g.,
surrounding medium dimensions, material properties (including
temperature and frequency factors of material conductivity), and
physics), the meshing parameters (i.e., how the volume is discretized),
and output statistics (e.g., time required to mesh, mesh element quality
measures).

#### sim.json

An example ***Sim*** configuration file is stored in
**config/templates/** for users to reference when creating their own
simulations of fiber responses to stimulation for a sample in a FEM. All
simulation configuration files are stored in the **config/user/sims/**
directory. ***Sim*** defines fiber types, fiber locations in the FEM,
fiber length, extracellular (e.g., pulse repetition frequency) and
intracellular stimulation, and input parameters to NEURON (e.g.,
parameters to be saved in the output, binary search algorithm bounds and
resolution). Since users may want to sweep parameters at the ***Sim***
configuration level (e.g., fiber types, fiber locations, waveforms), a
pared down copy of ***Sim*** that contains a single value for each
parameter (rather than a list) is saved within the corresponding
n\_sims/ directory. These pared down files are provided for convenience,
so that the user can inspect which parameters were used in a single
NEURON simulation, and they do not hold any other function within the
pipeline.

#### query\_criteria.json

In data analysis, summary, and plotting, the user needs to inform the
program which output data are of interest. The **query\_criteria.json**
file stores the “criteria” for a user’s search through previously
processed data. The **query\_criteria.json** file may be used to guide
the Query class’s searching algorithm in the run() method. We suggest
that all **query\_criteria.json**-like files are stored in the
**config/user/query\_criteria/** directory; however, the location of
these files is arbitrary, and when initializing the Query object, the
user must manually pass in the path of either the
**query\_criteria.json**-like file or the hard-coded criteria as a
Python dictionary. An instance of the Query class contains the
“criteria” and an empty \_result, which is populated by Query’s
run() method with found indices of ***Sample***, ***Model***, and
***Sim*** that match the criteria given.

Query’s run() method loops through all provided indices (i.e.,
***Sample***, ***Model***, ***Sim***) in the query criteria, and calls
\_match() when a possible match is found. Note that the presence of an
underscore in the \_match() method name indicates that it is for
internal use only (not to be called by external files). The \_match()
method compares its two inputs, (1) **query\_criteria.json** and (2)
either ***Sample*** (i.e., **sample.json),** ***Model*** (i.e.,
**model.json)**, or ***Sim*** (**sim.json)**; the two JSON files are
loaded into memory as Python dictionaries. The method returns a Boolean
indicating if the input configuration file satisfies the restricted
parameter values defined in **query\_criteria.json**. The user may
explicitly specify the indices of the ***Sample*, *Model*, and *Sim***
configuration files of interest simultaneously with restricted criteria
for specific parameter values. The indices added will be returned in
addition to matches found from the search criteria in the ***Sample***,
***Model***, and ***Sim*** criteria JSON Objects.

The **query\_criteria.json** file contains JSON Objects for each of the
***Sample*, *Model*, and *Sim*** configuration files. Within each JSON
Object, parameter keys can be added with a desired value that must be
matched in a query result. If the parameter of interest is found nested
within a JSON Object structure or list in the configuration file, the
same hierarchy must be replicated in the **query\_criteria.json** file.

The **query\_criteria.json** parameter “partial\_matches” is a Boolean
indicating whether the search should return indices of ***Sample*,
*Model*, and *Sim*** configuration files that are a partial match, i.e.,
the parameters in query\_criteria.json are satisfied by a subset of
parameters listed in the found JSON configuration.

The **query\_criteria.json** parameter “include\_downstream” is a
Boolean indicating whether the search should return indices of
downstream (***Sample***\>***Model***\>***Sim***) configurations that
exist if match criteria are not provided for them. For example, if only
criteria for a ***Sample*** and ***Model*** are provided, Query will
return the indices of ***Sample*** and ***Model*** that match the
criteria. In addition, the indices of the ***Sims*** downstream of the
matches are included in the result if “include\_downstream” is true
(since the user did not specify criteria for ***Sim***). Otherwise, if
“include\_downstream” is false, no ***Sim*** indices are returned.

###  config/system/

#### env.json

The **env.json** file stores the file paths for:

  - COMSOL

  - Java JDK

  - The project path (i.e., the path to the root of the ASCENT pipeline)

  - Destination directory for NEURON simulations to run (this could be
    the directory from which the user calls NEURON, or an intermediate
    directory from which the user will move the files to a computer
    cluster)

When the pipeline is run, the key-value pairs are stored as environment
variables so that they are globally accessible.

#### exceptions.json

The exceptions.json file contains a list of exceptions that are
intentionally thrown in the Python portion of the pipeline. Each error
has its own “code” (index), “text” (informative message hinting to the
reason the program failed), and a “source” (indicating in which Python
class and method the error occurred). As developers add new methods to
Python classes that inherit the Exceptionable class, appending errors
onto exceptions.json that are called from Python code file (i.e.,
self.throw(\<exception index\>)) will help give informative feedback to
the user.

#### materials.json

The **materials.json** file contains default values for material
properties that can be assigned to each type of neural tissue, each
electrode material, the extraneural medium, and the medium between the
nerve and inner cuff surface. The materials are referenced by using
their labels in the “conductivities” JSON Object of ***Model***.

#### fiber\_z.json

The **fiber\_z.json** file defines z-coordinates to be sampled along the
length of the FEM for different fiber types to be simulated in NEURON.
In some instances, the section lengths are a single fixed value. In
other instances, such as the MRG model (*19*), the section lengths are
defined for each fiber diameter in a discrete list. Section lengths can
also be a continuous function of a parameter, such as fiber diameter,
defined as a mathematical relationship in the form of a string to be
evaluated in Python. Additionally, the file contains instructions (e.g.,
flags) that corresponds to fiber-type specific operations in NEURON.

#### ci\_perineurium\_thickness.json

In the case of fascicles with exactly one inner perineurium trace for
each outer perineurium trace, to reduce the required computational
resources, the pipeline can represent the perineurium using a thin layer
approximation in COMSOL. Specifically, if ***Model’s*** “use\_ci”
parameter is true, the perineurium is modeled as a surface with a sheet
resistance (termed “contact impedance” in COMSOL) defined by the product
of the resistivity and thickness. The thickness is calculated as half of
the difference between the effective circular diameters of the outer and
inner perineurium traces. If each fascicle is only defined by a single
trace (rather than inner and outer perineurium traces), the user chooses
from a list of modes in ***Sample*** for assigning a perineurium
thickness (e.g., 3% of fascicle diameter (*46*),
“ci\_perineurium\_thickness” parameter in ***Sample***).

#### mesh\_dependent\_model.json

Since meshing can take substantial time and RAM, if the FEM has the same
geometry and mesh parameters as a previous model, this JSON file allows
the mesh to be reused if the mesh.mph file is saved. In
mesh\_dependent\_model.json, the keys match those found in ***Model***,
however, instead of containing parameter values, each key’s value is a
Boolean indicating true if the parameter value must match between two
***Model*** configurations to recycle a mesh, or false if a different
parameter value would not prohibit a mesh be reused. The
mesh\_dependent\_model.json file is used by our ModelSearcher Java
utility class.

## Python Utility Classes

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

###  Configurable

Configurable is inherited by other Python classes in the ASCENT pipeline
to grant access to parameter and data configuration JSON files loaded to
memory. Configurable has built-in exceptions that it throws which are
indexed negatively (-1 and below by convention) because it is
intrinsically unable to inherit from Exceptionable (errors indexed +1
and above by convention), which, in turn, (Exceptionable) is configured
by inheriting the Configurable class.

Configurable is an important class for developers to understand because
it is the mechanism by which instances of our Python classes inherit
their properties from JSON configuration files (e.g., sample.json,
model.json, sim.json, fiber\_z.json). The Configurable class takes three
input parameters:

#### SetupMode (from Enums):

Either NEW or OLD which determines if Configurable loads a new JSON
(from file) or uses data that has already been created in Python memory
as a dictionary or list, respectively.

#### ConfigKey (from Enums):

The ConfigKey indicates the choice of configuration data type and is
also the name of the configuration JSON file (e.g., ***sample.json,
model.json, sim.json, run.json, env.json)***.

#### Config:

The Config input to Configurable can take one of three data types. If
“SetupMode” is “OLD”, the value can be a dictionary or list of already
loaded configuration data. If “SetupMode” is “NEW”, the value must be a
string of the file path to the configuration file to be loaded into
memory.

###  Example use of Configurable:

When the Sample class is instantiated in Runner, it inherits
functionality from Configurable (see Sample constructor
\_\_init\_\_(self, exception\_config: list) in src/core/sample.py).

After the Sample class is instantiated, the ***Sample*** configuration
(index indicated in ***Run***) is added to the Sample class with:

sample.add(SetupMode.OLD, Config.SAMPLE,
all\_configs\[Config.SAMPLE.value\]\[0\])

With the ***Sample*** configuration available to the Sample class, the
class can access the contents of the JSON dictionary. For example, in
populate(), the Sample class gets the length of the scale bar from
***Sample*** with the following line:

self.search(Config.SAMPLE, ‘scale’, ‘scale\_bar\_length’)

###  Exceptionable

Exceptionable is a centralized way to organize and throw exceptions
(errors) to the user’s console. Exceptionable inherits functionality
from Configurable. Exceptionable, like Configurable, is initialized with
“SetupMode”, ConfigKey, and a Config. However, the data contents for
Exceptionable are specifically a list of exceptions stored in
**config/system/exceptions.json**. The contents of the exceptions
configuration file is a list of numbered errors with an associated text
description and error location that are printed to the console in the
event of a raised exception.

###  Saveable

Saveable is a simple Python class that, when inherited by a Python class
(e.g., Sample and Simulation) enables the class to save itself using
Saveable’s save() method. Using pickle.dump(), the object is saved as a
Python object to file at the location of the destination path, which is
an input parameter to save().

##  Submitting NEURON Jobs

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

We provide scripts for the user to submit NEURON jobs in src/neuron/. It
is suggested that the script ending in “.sh” is used for Linux-based
cluster contexts; on the other hand, if running locally, the environment
setup will likely be more specific to the machine, and the script ending
in “.py” is the better choice. The submit.sh acts as a buffer for
submit.py to set up the environment and load appropriate modules for job
submission. The submit.py script takes the input of the ***Run***
configuration and submits a NEURON call for each independent fiber
within an **n\_sim/. These scripts are called using similar syntax as**
pipeline.py**: “./submit.\<ext\> \<run indices\>,”** where \<run
indices\> is a space-separated list of integers. Note that these
submission scripts expect to be called from a directory with the
structure generated by Simulation.export\_nsims() at the location
defined by “ASCENT\_NSIM\_EXPORT\_PATH” in env.json.

##  Morphology Files

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Each mask must be binary (i.e., white pixels (‘1’) for the segmented
tissue and black pixels (‘0’) elsewhere) and must use Tagged Image File
Format (i.e., .tif, or .tiff). All masks must be defined within the same
field of view, be the same size, and be the same resolution. To convert
between pixels of the input masks to dimensioned length (micrometers), a
mask for the scale bar (s.tif) of known length (oriented horizontally)
must be provided (see “Scale Bar” in Fig. 5) and the length of the scale
bar must be indicated in ***Sample.***

The user is required to set the “MaskInputMode” in ***Sample***
(“mask\_input”) to communicate the contents of the segmented histology
files. Ideally, segmented images of boundaries for both the “outers”
(o.tif) and “inners” (i.tif) of the perineurium will be provided, either
as two separate files (o.tif and i.tif) or combined in the same image
(c.tif) (see “Inners”, “Outers”, and “Combined” in Fig. 5). However, if
only inners are provided—which identify the outer edge of the
endoneurium—a surrounding perineurium thickness is defined by the
“PerineuriumThicknessMode” in ***Sample
(“ci\_perineurium\_thickness”)***; the thickness is user-defined,
relating perineurium thickness to features of the inners (e.g., their
diameter). It should be noted that defining nerve morphology with only
inners does not allow the model to represent accurately fascicles
containing multiple endoneurium inners within a single outer perineurium
boundary (“peanut” fascicles; see an example in Fig. 5); in this case,
each inner trace will be assumed to represent a single independent
fascicle that does not share its perineurium with any other inners; more
accurate representation requires segmentation of the “outers” as well.

The user is required to set the “NerveMode” in ***Sample*** (“nerve”) to
communicate the contents of the segmented histology files. The outer
nerve boundary, if present, is defined with a separate mask (n.tif). In
the case of a compound nerve with epineurium, the pipeline expects the
outer boundary of the epineurium to be provided as the “nerve”. In the
case of a nerve with a single fascicle, no nerve mask is required—in
which case either the outer perineurium boundary (if present) or the
inner perineurium boundary (otherwise) is used as the nerve
boundary—although one may be provided if epineurium or other tissue
that would be within the cuff is present in the sample histology.

Lastly, an “orientation” mask (a.tif) can be optionally defined. This
mask should be all black except for a small portion that is white,
representing the position to which the cuff must be rotated. The angle
is measured *relative to the centroid of the nerve/singular fascicle*,
so this image should be constructed while referencing n.tif (or, if
monofascicular, i.tif, o.tif, or c.tif). By default, the 0º position of
our cuffs correspond with the coordinate halfway along the arc length of
the cuff inner diameter while the circular portion of a cuff’s diameter
is centered at the origin (“angle\_to\_contacts\_deg” in a “preset”
cuff’s JSON file). If a.tif is provided, other cuff rotation methods
(“cuff\_shift” in ***Model***, which calculate “pos\_ang”) are
overridden.

The user must provide segmented image morphology files, either from
histology or the mock\_morphology\_generator.py script, with a specific
naming convention in the **input/** directory.

  - Raw RGB image, to be available for convenience and used for data
    visualization: r.tif (optional).

  - Combined (i.e., inners and outers): c.tif.

  - Inners: i.tif
    
      - An “inner” is the internal boundary of the perineurium that
        forms the boundary between the perineurium and the endoneurium.

  - Outers: o.tif
    
      - An “outer” is the external boundary of the perineurium that
        forms the boundary between the perineurium and the epineurium or
        extraneural medium.

  - Scale bar: s.tif (scale bar oriented horizontally, required).

  - Nerve: n.tif (optional for monofascicular nerves).

  - Orientation: a.tif (optional).

For an example of input files, see Fig. 5. The user must properly set
the “MaskInputMode” in ***Sample*** (“mask\_input”) for their provided
segmented image morphology files.

##  Python MockSample Class for Creating Binary Masks of Nerve Morphology

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

MockSample is a Python class that manages the *data* and contains all
operations to create binary masks of mock nerve morphology (i.e., nerve:
n.tif, inners: i.tif, and scale bar: s.tif) to use as inputs to the
pipeline.

The user defines the parameter values in
config/user/mock\_samples/\<mock\_sample\_index\>.json (with a template
provided in config/templates/mock\_sample.json). The mock sample
morphology is then created using the JSON file by executing “python run
mock\_morphology\_generator \<mock\_sample\_index\>” at the project
root. The mock morphology generator uses the MockSample Python class to
create binary images of the nerve, inner perineurium traces (fascicles),
and the scale bar in **input/\<NAME\>/** (NAME is analogous to the
“sample” parameter in ***Sample***, following the standard naming
convention**),** which allow the pipeline to function as if binary
images of segmented histology were provided. The
\<mock\_sample\_index\>.json file and the resulting segmented nerve
morphology files are automatically saved in **input/\<NAME\>/**.

MockSample is Exceptionable, Configurable, and has instance attributes
of “nerve” and a list “fascicles”. After the MockSample class is
initialized, a mock\_sample.json file is added to the class instance.
The mock\_morphology\_generator.py script configures an instance of the
MockSample class using the first input argument, which references the
index of a JSON file stored in config/user/mock\_samples/.

In mock\_morphology\_generator.py, MockSample’s methods make\_nerve()
and make\_fascicles() are called to create ellipses for the nerve and
fascicles in memory based on the parameters in the mock\_sample.json
file. MockSample’s methods ensure that the fascicles have a minimum
distance between each fascicle boundary and the nerve and between
fascicle boundaries. Lastly, MockSample’s make\_masks() method is called
on the class instance to create binary masks and save them as TIFs in
the input/\<NAME\>/ directory.

##  Python Classes for Representing Nerve Morphology (Sample)

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The nerve cross section includes the outer nerve trace (if present; not
required for monofascicular nerves) and, for each fascicle, either a
single “inner” perineurium trace or both “inner” and “outer” perineurium
traces. We provide automated control to correct for tissue shrinkage
during histological processes (*59*). Morphology metrics (e.g., nerve
and fascicle(s) cross-sectional areas and centroids, major and minor
axis lengths, and rotations of the best-fit ellipses) are automatically
reported in ***Sample.***

###  Trace

Trace is the core Python class for handling a list of points that define
a closed loop for a tissue boundary in a nerve cross section (see
“Tissue Boundaries” in Fig. 5). Trace has built-in functionality for
transforming, reporting, displaying, saving, and performing calculations
on its data contents and properties. Python classes Nerve, Fascicle, and
Slide are all special instances or hierarchical collections of Trace.

A Trace requires inputs of a set of (x,y)-points that define a closed
loop and an exceptions JSON configuration file. The z-points are assumed
to be ‘0’. The Trace class already provides many built-in
functionalities, but any further user-desired methods needed to either
mutate or access nerve morphology should be added to the Trace class.

Trace uses the *OpenCV, Pyclipper,* and *Shapely* Python packages to
support modifier methods (e.g., for performing transformations):

  - scale(): Used to assign dimensional units to points and to correct
    for shrinkage of nerve tissues during processing of histology.

  - rotate(): Performs a rigid rotational transformation of Trace about
    a point (positive angles are counter-clockwise and negative are
    clockwise).

  - shift(): performs a 2D translational shift to Trace (in the
    (x,y)-plane, i.e., the sample cross section).

  - offset(): Offsets Trace’s boundary by a discrete distance from the
    existing Trace boundary (non-affine transformation in the
    (x,y)-plane, i.e., the sample cross section).

  - pymunk\_poly(): Uses *Pymunk* to create a body with mass and inertia
    for a given Trace boundary (used in deform(), the fascicle
    repositioning method, from the Deformable class).

  - pymunk\_segments(): Uses *Pymunk* to create a static body for
    representing intermediate nerve boundaries (used in deform(), the
    fascicle repositioning method, from the Deformable class).

Trace also contains accessor methods:

  - within(): Returns a Boolean indicating if a Trace is completely
    within another Trace.

  - intersects(): Returns a Boolean indicating if a Trace is
    intersecting another Trace.

  - centroid(): Returns the centroid of the best fit ellipse of Trace.

  - area(): Returns the cross-sectional area of Trace.

  - random\_points(): Returns a random list of coordinates within the
    Trace (used to define axon locations within the Trace).

Lastly, Trace has a few utility methods:

  - plot(): Plots the Trace using formatting options (i.e., using the
    plt.plot format, see [Matplotlib
    documentation](https://matplotlib.org/contents.html)
    (<https://matplotlib.org/contents.html>) for details).

  - deepcopy(): Fully copy of an instance of Trace (i.e., copy data, not
    just a reference/pointer to original instance).

  - write(): Writes the Trace data to the provided file format
    (currently, only COMSOL’s
    [sectionwise](https://www.comsol.com/fileformats) format
    (<https://www.comsol.com/fileformats>—ASCII with .txt extension
    containing column vectors for x- and y-coordinates—is supported).

###  Nerve

Nerve is the name of a special instance of Trace reserved for
representing the outer nerve (epineurium) boundary. It functions as an
alias for Trace. An instance of the Nerve class is created if the
“NerveMode” in ***Sample*** (“nerve”) is “PRESENT”.

###  Fascicle

Fascicle is a class that bundles together instance(s) of Trace to
represent a single fascicle in a slide. Fascicle can be defined with
either (1) an instance of Trace representing an outer perineurium trace
and one or more instances of Trace representing inner perineurium
traces, or (2) an inner perineurium trace that is subsequently scaled to
make a virtual outer using Trace’s methods deepcopy() and offset() and
the perineurium thickness defined by the “PerineuriumThicknessMode” in
***Sample*** (“ci\_perineurium\_thickness”). Upon instantiation,
Fascicle automatically validates that each inner instance of Trace is
fully within its outer instance of Trace and that no inner instance of
Trace intersects another inner instance of Trace.

Fascicle contains methods for converting a binary mask image of
segmented fascicles into instances of the Fascicle class. The method
used depends on the contents of the binary image inputs to the pipeline
as indicated by the “MaskInputMode” in ***Sample*** (“mask\_input”)
(i.e., INNER\_AND\_OUTER\_SEPARATE, INNER\_AND\_OUTER\_COMPILED, or
INNERS). For each of the mask-to-Fascicle conversion methods, the OpenCV
Python package finds material boundaries and reports their nested
hierarchy (i.e., which inner Traces are within which outer Traces,
thereby associating each outer with one or more inners). The methods are
expecting a *maximum* hierarchical level of 2: one level for inners and
one level for outers.

  - If separate binary images were provided containing contours for
    inners (i.tif) and outers (o.tif), then the “MaskInputMode” in
    ***Sample*** (“mask\_input”) is INNER\_AND\_OUTER\_SEPARATE; in this
    case, the Fascicle class uses its separate\_to\_list() method.

  - If a single binary image was provided containing combined contours
    of inners and outers (c.tif), then the “MaskInputMode” in
    ***Sample*** (“mask\_input”) is INNER\_AND\_OUTER\_COMPILED; in this
    case, the Fascicle class uses its compiled\_to\_list() method.

  - If only a binary image was provided for contours of inners (i.tif),
    the “MaskInputMode” (“mask\_input” in ***Sample)*** is INNERS; in
    this case, Fascicle class uses its inner\_to\_list() method.

Additionally, Fascicle has a write() method which saves a Fascicle’s
inner (one or many) and outer Traces to files that later serve as inputs
for COMSOL to define material boundaries in a nerve cross section
([sectionwise file format](https://www.comsol.com/fileformats)
(<https://www.comsol.com/fileformats>), i.e., ASCII with .txt extension
containing column vectors for x- and y-coordinates). Lastly, Fascicle
has a morphology\_data() method which uses Trace’s area() and ellipse()
methods to return the area and the best-fit ellipse centroid, axes, and
rotation of each outer and inner as a JSON Object to ***Sample***.

###  Slide

The Slide class represents the morphology of a single transverse cross
section of a nerve sample (i.e., nerve and fascicle boundaries). An
important convention of the pipeline is that the nerve is always
translated such that its centroid (i.e., from best-fit ellipse) is at
the origin (x,y,z) = (0,0,0) and then extruded in the positive
(z)-direction in COMSOL. Slide allows operations such as translation and
plotting to be performed on all Nerve and Fascicle Traces that define a
sample collectively.

To create an instance of the Slide class, the following items must be
defined:

  - A list of instance(s) of the Fascicle class.

  - “NerveMode” from ***Sample*** (“nerve”) (i.e., PRESENT as in the
    case of nerves with epineurium (n.tif) or NOT\_PRESENT).

  - An instance of the Nerve class if nerve mode is PRESENT.

  - A Boolean for whether or not to reposition fascicles within the
    nerve from “ReshapeNerveMode” in ***Sample***.

  - A list of exceptions.

The Slide class validates, manipulates, and writes its contents.

  - In Slide’s validation() method, Slide returns a Boolean indicating
    if its Fascicles and Nerve Traces are overlapping or too close to
    one another (based on the minimum fascicle separation parameter in
    ***Sample***).

<!-- end list -->

  - In Slide’s move\_center() method, Slide repositions its contents
    about a central coordinate using Trace’s shift() method available to
    both the Nerve and Fascicle classes (by convention, in ASCENT this
    is (x,y)=(0,0)).

  - In Slide’s reshaped\_nerve() method, Slide returns the deformed
    boundary of Nerve based on the “ReshapeNerveMode” in ***Sample***
    (“reshape\_nerve”) (e.g., CIRCLE).

  - Using the methods of Nerve and Fascicle, which are both
    manifestations of Trace, Slide has its own methods plot(), scale(),
    and rotate().

  - Slide has its own write() method which determines the file structure
    to which the Trace contours are saved to file in **samples/\<sample
    index\>/slides/.**

*Note that the sample data hierarchy is capable of containing more than
a single Slide instance (the default being 0 as the cassette index and 0
as the section index, hence the 0/0 seen in* **Fig. S14** *even though
the pipeline data processing assumes that only a single Slide exists.
This will allow the current data hierarchy to be backwards compatible if
multi-Slide samples are processed in the future.*

###  Map

Map is a Python class used to keep track of the relationship of the
longitudinal position of all Slide instances for a Sample class. At
present, the pipeline only supports models of nerves with constant
cross-sectional area, meaning only one Slide is used per FEM, but this
class is implemented for future expansion of the pipeline to construct
three-dimensional nerve models with varying cross section (e.g., using
serial histological sections). If only one slide is provided, Map is
generated automatically, and the user should have little need to
interact with this class.

###  Sample

The Sample class is initialized within Runner’s run() method by loading
***Sample*** and ***Run*** configurations. First, Sample’s
build\_file\_structure() method creates directories in **samples/ and
populates them with the user’s file inputs from input/\<NAME\>/;** the
images are copied over for subsequent processing, as well as for
convenience in creating summary figures. Sample then uses its populate()
method to construct instances of Nerve and Fascicle in memory from the
input sample morphology binary images (see Fascicle class above for
details). Sample’s populate() method packages instances of Nerve and
Fascicle(s) into an instance of Slide.

Sample’s scale() method is used to convert Trace points from pixel
coordinates to coordinates with units of distance based on the length of
the horizontal scale bar as defined in ***Sample*** (micrometers) and
the width of the scale bar (pixels) in the input binary image (s.tif).
The scale bar needs to be a perfectly horizontal line. Sample’s scale()
method is also used within populate() to correct for shrinkage that may
have occurred during the histological tissue processing. The percentage
increase for shrinkage correction in the slide's 2D geometry is stored
as a parameter “shrinkage” in ***Sample. Additionally***, Slide has a
move\_center() method which is used to center Slide about a point within
populate(). Note that Sample is centered with the centroid of the
best-fit ellipse of the outermost Trace (Nerve if “NerveMode” in
***Sample*** (“nerve”) is “PRESENT”, outer Trace if “NerveMode” is
“NOT\_PRESENT”) at the origin (0,0,0). Change in rotational or
translational placement of the cuff around the nerve is accomplished by
moving the cuff and keeping the nerve position fixed.

Sample’s populate() method also manages operations for saving tissue
boundaries of the Sample (Nerve and Fascicles) to CAD files
(**slides/\#/\#/sectionwise2d/**) for input to COMSOL with Sample’s
write() method.

Sample’s output\_morphology\_data() method collects sample morphology
information (area, and the best-fit ellipse information: centroid, major
axis, minor axis, and rotation) for each original Trace (i.e., Fascicle
inners and outers, and Nerve) and saves the data under “Morphology” in
***Sample.***

Lastly, since Sample inherits Saveable, Sample has access to the save()
method which saves the Python object to file.

###  Deformable

If “DeformationMode” in ***Sample*** (“deform”) is set to NONE, then the
Deformable class takes no action. However, if “DeformationMode” in
***Sample*** is set to PHYSICS, then Deformable’s deform() method
simulates the change in nerve cross section that occurs when a nerve is
placed in a cuff electrode. Specifically, the outer boundary of a
Slide’s Nerve mask is transformed into a user-defined final geometry
based on the “ReshapeNerveMode” in ***Sample*** (i.e., CIRCLE) while
maintaining the cross-sectional area. Meanwhile, the fascicles (i.e.,
outers) are repositioned within the new nerve cross section in a
physics-based way using Pymunk (*56*), a 2D physics library, in which
each fascicle is treated as rigid body with no elasticity as it is
slowly “pushed” into place by both surrounding fascicles and the nerve
boundary (**Fig. S15**).

The deform() method updates the nerve boundary to
intermediately-deformed nerve traces between the nerve’s
“boundary\_start” (i.e., the Trace’s profile in segmented image) and
“boundary\_end” (i.e., the Trace’s profile after accommodation to the
cuff’s inner diameter, which is determined by the “ReshapeNerveMode”
(“reshape\_nerve”) while the fascicle contents are allowed to
rearrange in a physics-space. By default, all fascicles have the same
“mass”, but their moment of inertia is calculated for each fascicle
based on its geometry (see Trace’s pymunk\_poly() method). Each fascicle
is also assigned a “friction coefficient” of 0.5 as well as a “density”
of 0.01. These measurements are mostly important as they relate to one
another, not as absolute values. Importantly, we set the elasticity of
all the fascicles to 0, so all kinetic energy is absorbed, and fascicles
only move if they are directly pushed by another fascicle or by the
nerve barrier. In Sample’s populate() method, the final fascicle
locations and rotations returned by the deform() method are then applied
to each fascicle using the Fascicle class’s shift() and rotate()
methods.

Deformable’s convenience constructor, from\_slide(), is automatically
called in Sample’s populate() method, where a slide is deformed to user
specification. The from\_slide() method takes three input arguments: The
Slide object from which to construct the current Deformable object, the
“ReshapeNerveMode” (e.g., CIRCLE), and the minimum distance between
fascicles. If only inners are provided, virtual outers interact during
nerve deformation to account for the thickness of the perineurium. Each
inner’s perineurium thickness is defined by the
“PerineuriumThicknessMode” in ***Sample***
(“ci\_perineurium\_thickness”), which specifies the linear
relationship between inner diameter and perineurium thickness defined in
config/system/ci\_peri\_thickness.json (**Table S4**). Deformable’s
from\_slide() method uses Deformable’s deform\_steps() method to
calculate the intermediately-deformed nerve traces between the
boundary\_start and the boundary\_end, which contain the same number of
points and maintain nerve cross-sectional area. The deform\_steps()
method maps points between boundary\_start and boundary\_end in the
following manner. Starting from the two points where the major axis of
the Nerve’s best-fit ellipse intersects boundary\_start and
boundary\_end, the algorithm matches consecutive boundary\_start and
boundary\_end points and calculates the vectors between all point pairs.
The deform\_steps() method then returns a list of
intermediately-deformed nerve traces between the boundary\_start and
boundary\_end by adding linearly-spaced portions of each point pair’s
vector to boundary\_start. Note also that by defining “deform\_ratio”
(value between 0 and 1) in ***Sample***, the user can optionally
indicate a partial deformation of the Nerve.

Enforcing a minimum fascicle separation that is extremely large (e.g.,
20 µm) can cause inaccurate deformation, as fascicles may be unable to
satisfy both minimum separation constraints and nerve boundary
constraints.

To maintain a minimum distance between adjacent fascicles, the
Deformable’s deform() method uses Trace’s offset() method to perform a
non-affine scaling out of the fascicle boundaries by a fixed distance
before defining the fascicles as rigid bodies in the pygame physics
space. At regular intervals in physics simulation time, the nerve
boundary is updated to the next Trace in the list of
intermediately-deformed nerve traces created by deform\_steps(). This
number of Trace steps defaults to 36, but can be optionally set in
***Sample*** with the “morph\_count” parameter by the user. It is
important to note that too few Trace steps can result in fascicles lying
outside of the nerve during deformation, while too many Trace steps can
be unnecessarily time-intensive. We’ve set the default to 36 because it
tends to minimize both of the aforementioned issues for all sample sizes
and types that we have tested.

The user may also visualize nerve deformation by setting the
“deform\_animate” argument to true in sample.populate() (called in
Runner’s run() method). Visualizing sample deformation can be helpful
for debugging, but increases computational load and slows down the
deformation process significantly. When performing deformation on many
slides, we advise setting this flag to false.

##  Creating Sample-Specific Nerve Morphologies in COMSOL

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

###  ModelWrapper.addNerve()

The addNerve() method adds the nerve components to the COMSOL “model”
object using Java. If the “NerveMode” in ***Sample*** (“nerve”) is
“PRESENT” the program creates a part instance of epineurium using the
createNervePartInstance() method in Part (src/model/Part.java). The
createNervePartInstance() method then searches through all directories
in fascicles/ for the sample being modeled, and, for each fascicle,
assigns a path for the inner(s) and outer in a HashMap. The HashMap of
fascicle directories is then passed to the createNervePartInstance()
method in Part which adds fascicles to the COMSOL “model” object.

###  Part.createNervePartInstance()

The createNervePartInstance() method in Part (src/model/Part.java)
creates three-dimensional representations of the nerve sample including
its endoneurium, perineurium, and epineurium. The
createNervePartInstance() method defines domain and surface geometries
and contributes them to COMSOL selections (lists of indices for domains,
surfaces, boundaries, or points), which are necessary to later assign
physics properties.

#### Fascicles

ASCENT uses CAD [sectionwise](https://www.comsol.com/fileformats)
(<https://www.comsol.com/fileformats>) files (i.e., ASCII with .txt
extension containing column vectors for x- and y-coordinates) created by
the Python Sample class to define fascicle tissue boundaries in COMSOL.

We provide the “use\_ci” mode in ***Model*** to model the perineurium
using COMSOL’s contact impedance boundary condition for fascicles with
only one inner (i.e., endoneurium) domain for each outer (i.e.,
perineurium) domain). If “use\_ci” mode is true, the perineurium for all
fascicles with exactly one inner and one outer is represented with a
contact impedance. The pipeline does not support control of using the
contact impedance boundary condition on a fascicle-by-fascicle basis.

The createNervePartInstance() method in Part (src/model/Part.java)
performs a directory dive on the output CAD files
**samples/\<sample\_index\>/slides/\<\#\>/\<\#\>/sectionwise2d/fascicles/\<outer,
inners\>/** from the Sample class in Python to create a fascicle for
each outer. Depending on the number of corresponding inners for each
outer saved in the file structure and the “use\_ci” mode in ***Model***,
the program either represents the perineurium in COMSOL as a surface
with contact impedance (FascicleCI: Fascicles with one inner per outer
and if “use\_ci” mode is true) or with a three-dimensional meshed domain
(FascicleMesh: Fascicles with multiple inners per outer or if “use\_ci”
parameter is false).

#### Epineurium

The createNervePartInstance() method in Part (src/model/Part.java)
contains the operations required to represent epineurium in COMSOL. The
epineurium cross section is represented as a circle from the input
epineurium boundary and is then extruded into the third dimension. This
is only performed if the “NerveMode” (i.e., “nerve”) in ***Sample is
“PRESENT” and n.tif is provided.***

##  Micro-Leads Cuff Measurements

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

We collected and measured images of 200, 300, and 400 µm Micro-Leads
Neuro cuffs (Somerville, MA) (**Fig. S16**, **Table S6**).

We also collected and measured images of 100 µm Micro-Leads cuffs, which
had a different cross section from the larger diameter cuffs, and are
therefore reported separately (**Fig. S17**, **Table S7**).

For all “preset” cuff JSON files based on our Micro-Leads cuff
measurements, we recessed the contacts by 50 µm. Though we were not able
to directly measure the recess depth of the contacts, Micro-Leads
informed us that the surface of the electrode metal could never be
recessed by more than \~60-70 µm.

##  Creating Custom Preset Cuffs from Instances of Part Primitives

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The operations by which cuffs are added to the COMSOL “model” object are
contained in the Java Part class (src/model/Part.java). A complete cuff
design is defined by a JSON file (e.g., Purdue.json) stored in
**config/system/cuffs/**, which we call a “preset” cuff, containing
parameterizations and material assignments for part primitives that
together represent an entire cuff electrode, including contact “recess”
and “fill” (i.e., saline, mineral oil, or encapsulation tissue). The
contents of the “preset” JSON file direct the Part class on which part
primitives to add as well as their size, shape, placement, and material
function (i.e., cuff “insulator”, contact “conductor”, contact “recess”,
and cuff “fill”). **Fig. S18** shows some examples of “preset” cuffs
constructed from our library of COMSOL part primitives which are
included in the pipeline repository in config/system/cuffs/. **Users
should not modify existing “preset” cuff files. Rather, a user should
use our “preset” cuffs as a guide in constructing their own custom
cuffs, which require a unique file name.** Once a cuff is defined as a
“preset” in **config/system/cuffs/ as its own JSON file, the user may
choose to place the cuff on a nerve in COMSOL using the “preset”
parameter in *Model*.**

We provide a COMSOL file in examples/parts/sandbox.mph that contains our
library of “Geometry Parts” (i.e., part primitives) for users to
assemble into their own cuffs in the COMSOL GUI. After a part primitive
is defined in the “Geometry Parts” node in the COMSOL GUI, under
“Component 1”, the user may secondary-click on the “Geometry 1” node
“Parts” and select a part primitive. Importantly, the order of
instantiated parts in the “Geometry 1” node matters for proper material
assignment; the user must consider that when a new part occupies volume
within a previously instantiated part, COMSOL will override the previous
material assignment for the shared volume with the latter created part’s
material assignment. For example, if a user is modeling a cuff
containing an embedded contact electrode (i.e., the contact surface is
flush with the insulator’s inner surface) and the entire cuff is bathed
in saline (i.e., surgical pocket), the user would (1) add the part
primitive for the saline cuff “fill” since it is the outer-most domain,
(2) add the cuff “insulator” which would override its volume within the
saline, and (3) add the contact “conductor” which would override the
cuff insulator domain within the contact conductor. The order of
instantiation of part primitives in COMSOL mirrors the order of the
parts listed in the “preset” JSON file.

The part’s required instantiation “Input Parameters” (in the “Settings”
tab) have default values (found in the “Expression” dialogue boxes) that
should be overridden and populated using parameter values to define the
geometry of the part in your preset’s implementation. The “Expression”
dialogue boxes must contain parameter values already defined in a
“Parameter Group” under the “Global Definitions” node (i.e., parameter
names for either constants with units (e.g., “5 \[um\]”) or mathematical
relationships between other parameters (e.g., “parameter1 +
parameter2”)). The parameter values in the “Parameter Group” under the
“Global Definitions” node are populated with the list of “params” in the
“preset” cuff JSON file (explained in more detail below).

Once the user has succeeded in assembling their cuff in the COMSOL GUI
from parameterized instantiations of parts in
examples/parts/sandbox.mph, they are ready to create a new “preset” cuff
JSON file in config/system/cuffs/. See the existing files in that
directory for examples. The required elements of a “preset” cuff JSON
file are shown in the skeleton structure below:

{

  "code": String

  "instances": \[

    {

      "type": String,

      "label": Double,

      "def": {

"parameter1": String // key is name of expected parameter in COMSOL

… // for all parameters (specific for part primitive “type”)

},

      "materials": \[

{

"info": String,

"label\_index": Integer

}

… // for all materials in a part

\]

    }

    … // for all instances

   \]

"params": \[

{

"name": String, // e.g., “parameter1\_\<code\_value\>” … such as
“pitch\_Pitt”

"expression": String,

"description": String

}

… // for all parameters

\]

  },

"expandable": Boolean,

"angle\_to\_contacts\_deg": Double,

"offset": {

"parameter1": Double,

// parameter must be defined in “params” list, value is weight of
parameter value

// (e.g., if radius of wire contact, need 2 to get contributing radial
distance

// between nerve and cuff)

… // for all parameters informing how much “extra” space needed in cuff

}

}

“code”: The value (String) is a unique identifier for the parameters
that are needed to define this cuff. All parameters in the “params”
\[Object, …\] will need to end with the characters of this code preceded
by “\_” (e.g., “code” = “Pitt”, the “pitch” parameter for the separation
between contacts would be “pitch\_Pitt”).

“instances”: The value is a list of JSON Objects, one for each part
instance needed to represent the cuff. Within each part instance JSON
Object, the user must define:

  - “type”: The value (String) defines which known primitive to
    instantiate, which matches the switch-case in BOTH
    Part.createCuffPartPrimitive() AND Part.createCuffPartInstance() in
    Java (src/model/Part.java) behind the scenes.

  - “label”: The value (String) defines the label that will show up in
    the COMSOL file to annotate the instance of the part primitive in
    the construction of your COMSOL FEM.

  - “def”: The value (Object) contains all parameters required to
    instantiate the chosen part primitive. The key-value pairs will
    match the values entered in the COMSOL GUI for a part (i.e.,
    “Settings” -\> “Input Parameters” panel) in
    examples/parts/sandbox.mph.
    
      - Key-value pairs in this JSON Object will vary depending on the
        part primitive as defined in “type”. For each parameter key, the
        value is a String containing a mathematical expression (of
        parameters) for COMSOL to evaluate.

  - “materials”: List of JSON Objects for each material assignment in a
    part instance (*usually* this is just one material; contacts with
    recessed domains will have one material for the conductor and one
    material for the recessed domain as the part instance will create
    two separate domains with independent selections)
    
      - “info”: The value (String) is the function of the domain in the
        FEM (i.e., “medium”, cuff “fill”, cuff “insulator”, contact
        “conductor”, and contact “recess”) that is used to assign
        material properties to a selected domain. The value will match a
        key in the “conductivities” JSON Object in ***Model***.
    
      - “label\_index”: The value (Integer) corresponds to the index of
        the selection for the domain (in im.labels, defined
        independently for each primitive case in
        Part.createCuffPartPrimitive() – see code in
        src/model/Part.java) to be assigned to the material function.
        Note that im.labels are indexed starting at 0.

“params”: The value is a list of JSON Objects, one for each parameter
used to define parameterizations of part primitives in COMSOL’s Global
Definitions. The structure of each JSON Object is consistent with the
format of the dialogue boxes in each “Parameters” group (i.e., “Name”,
“Expression”, “Description”) where the parameters are populated in the
COMSOL GUI:

  - “name”: The value (String) is the name of the parameter.

  - “expression”: The value (String) is the expression/constant with
    units that COMSOL will evaluate. Therefore, if the value is a
    constant, units wrapped in “\[\]” are required (e.g., “5 \[um\]”).
    If the value is an expression relating other parameters (that
    already are dimensioned with units) with known mathematical
    expressions (e.g., multiply “\*”, divide “/”, add “+”, subtract “-”,
    exponent “^”, trigonometric formulas: “sin()”, “cos()”, “tan()”,
    “asin()”, “acos()”, “atan()”), do not add units after the
    expression.

  - “description”: The value (String) can be empty (i.e., “”) or may
    contain a description of the parameter such as a reference to the
    source (e.g., published patent/schematics) or a note to your future
    self.

“expandable”: The value (Boolean) tells the system whether to expect the
implementation of the cuff in COMSOL to be able to expand beyond the
manufactured resting cuff diameter to fit around a nerve. For a cuff to
be expandable, it must be constructed from part primitives that have
been parameterized to expand as a function of “R\_in”. See
config/system/cuffs/Purdue.json for an example of an expandable cuff.

“angle\_to\_contacts\_deg”: The value (Double, units: degrees) defines
the angle to the contact point of the nerve on the inside of the cuff of
the cuff (measured counterclockwise from the +x-axis before any
rotation/deformation of the cuff).

“offset”: The JSON Object contains keys that are names of parameters
defined in the list of “params” in this “preset” cuff file. If the inner
diameter of the cuff must expand to allow for additional distance
between the nerve and “R\_in” (the inner surface of the cuff insulator),
the user adds key-value pairs for the offset buffer here. For each known
parameter key, the user sets the value (Double) to be the multiplicative
factor for the parameter key. The list of key-value pairs can be empty,
as is the case for most cuffs. Once offset is added to a cuff, the
values are automatically used in Runner’s compute\_cuff\_shift() method
().

For example usage of this functionality, see
config/system/cuffs/Purdue.json as replicated below:

"offset": {

"sep\_wire\_P”: 1, // sep\_wire\_P is the separation between the wire
contact and the

// inner diameter of the cuff

“r\_wire\_P”: 2 // r\_wire\_P is the radius of the circular cross
section of the

// wire contact (i.e., half of the wire’s gauge)

}

// the above JSON Object adds an offset buffer between the nerve and the
inner

// diameter of the cuff of : (1\*sep\_wire\_P) + (2\*r\_wire\_P)

##  Creating New Part Primitives

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Though we provide a library of part primitives to assemble
representations of many cuff electrodes as shown in
examples/parts/sandbox.mph, users may find it necessary to add their own
part primitives for representing their custom cuff electrode designs.
Use the following instructions as a guide and link to resources for
creating a new part primitive.

The COMSOL GUI has a “Geometry Parts” node under the “Global
Definitions”. The pipeline adds part primitives—i.e., the geometry of
different pieces of cuff electrodes (e.g., contacts (**Fig. S19**),
insulators (**Fig. S20**)), cuff fill (e.g., encapsulation tissue,
mineral oil, saline), or medium (e.g., surrounding muscle, fat)—as
“parts” under “Geometry Parts”. Their resulting volumes (domains),
surfaces, and points (used for point current sources) are added to the
list of “cumulative selections” which are later used to assign
appropriate mesh settings, material properties, and boundary conditions.

1\. Create and label your part. Open up examples/parts/sandbox.mph,
secondary-click on “Geometry Parts”, choose “3D Part”. Give your part an
appropriate label as it will later be used in creating “preset” cuff
JSON files and as a flag for the primitive in our Java Part class
(src/model/Part.java).

2\. Define your part’s geometry. Secondary-click on the new part under
“Geometry Parts” to add the geometry operations required to construct
your cuff (e.g., “Block”, “Cone”, “Cylinder”, “Sphere”, “More
Primitives”, “Work Plane”). See the operations under the other part
primitives in sandbox.mph as a guide in creating your geometry, as well
as [COMSOL's
documentation](https://cdn.comsol.com/doc/5.5/IntroductionToCOMSOLMultiphysics.pdf)
(<https://cdn.comsol.com/doc/5.5/IntroductionToCOMSOLMultiphysics.pdf>,
in particular their “Appendix A – Building a Geometry”) and
[“Introductory Video Series on How to Build Geometries in
COMSOL”](https://www.comsol.com/video/introductory-video-series-on-how-to-build-geometries-in-comsol)
(<https://www.comsol.com/video/introductory-video-series-on-how-to-build-geometries-in-comsol>).
In creating your geometry, carefully label each operation to improve
readability of your geometry operations. Taking care to label the
operations will not only help to communicate to other users and your
future self what operations must occur, but also will help you in
cleaning up your Java code in the Part class (part of step 6). The
dimensions and locations of part geometries should refer to “Input
Parameters” or parameters stored in a parameters group under “Global
Definitions”.

3\. Assign each feature of interest (i.e., volumes/domains, surfaces,
points) to a “Cumulative selection”. The final form of domains that you
will want to assign to a material property need to be assigned to a
“Cumulative selection”, which can be found for the final geometry
operation under the “Settings” tab. In “Settings”, under the “Contribute
to” drop down menu within the “Selections of Resulting Entities”
section, the first time you refer to a cumulative selection you will
need to click the “New” button and type in the name of the selection.
Again, take care to give an informative label. Our convention, though
not required, is to make the cumulative selection names in all capitals
to improve code readability.

4\. Compact sandbox.mph file history. File -\> Compact History removes
any operations you may have tested but did not ultimately use to create
your part.

5\. Export Java code. Go to File -\> Save As, give a meaningful
path/file name, and change the file type to “Model File for Java
(\*.java)”.

6\. Add the operations for your part primitive to the
Part.createCuffPartPrimitive() method in Java (src/model/Part.java).
With the text editor of your choice, open the newly created \*.java
file. Toward the bottom of the file, the operations you just performed
in COMSOL are contained in a block of code. Performing a “Command+F” (on
Mac) or “Control+F” on Windows for your new part primitive’s name that
you gave in the GUI (from step 1) should take you to the first line of
the code block of interest, which looks like:

“model.geom(“part\<\#\>”).label(\<your part’s name\>);

All subsequent lines starting with “model.geom(“part\<\#\>”)” are of
interest. Copy them to your clipboard. With
Part.createEnvironmentPartPrimitive() as a guide (since it is by far the
simplest and most contained “primitive” – in reality it is just a
cylinder contributed to the “MEDIUM” cumulative selection), add your
lines to Part.createCuffPartPrimitive().

  - Add a “case” in the switch-case (e.g., case “TubeCuff\_Primitive”).
    Within this case-block, all operations for the new primitive will be
    added.

  - For each line in your code (copied from the exported \*.java file)
    that begin with
    “model.geom.(“part\<\#\>”).inputParam().set(“\<my\_parameter\>”,
    “\<default\_value\>”), at the top of your new case-block, add the
    following line to set the “Input Parameters” you established in the
    COMSOL GUI:
    
      - mp.set(“\<my\_parameter\>”, “\<default\_value\>”)

  - Still looking at Part.createEnvironmentPartPrimitive() as an
    example, now create your list of “selections” in “im.labels” which
    are the lines that follow after the “Input Parameters” are defined.
    Then add the for loop that loops over the im.labels \[String, …\]
    adding them to COMSOL’s selections. These lines will look like:

im.labels = new String\[\] {

“\<MY\_CUMULATIVE SELECTION\_1\>”, // note: This is index 0

“\<MY\_CUMULATIVE SELECTION\_2\>”, // note: This is index 1

…

}

for (String cselLabel : im.labels) {

model.geom(id).selection().create(im.next(“csel”, cselLabel),
“CumulativeSelection”).label(cselLabel)

}

  - The lines that follow the Cumulative Selection labeling add the
    geometry features of the COMSOL part which COMSOL has also
    conveniently exported for you in the \*.java file. Our Java
    IdentifierManager utility class abstracts away from COMSOL’s
    indexing system to improve code readability. Our “IdentifierManager”
    class enables the user to access previously defined selection tags
    by an informative label programmatically.
    Part.createEnvironmentPartPrimitive() and
    Part.createCuffPartPrimitive() are also great working examples of
    how we use the COMSOL plugin in an IDE to clean up the code (e.g.,
    creating a COMSOL “GeomFeature” to shorten the length of each line).

  - End the case for your new part primitive with a “break;” (this is
    very important\!)

7\. Add the operations for your part primitive to the
Part.createCuffPartInstance() method (src/model/Part.java).

  - Create a List\[String\] containing the “Input Parameters” you
    established in the COMSOL GUI. These lines will look like:

String\[\] myPrimitiveParameters = {

“\<my\_parameter1\>”,

“\<my\_parameter2\>”,

… // for all Input Parameters

}

  - Add a for loop that adds all the “Input Parameters” to the part
    instance. These lines will look like:

for (String param : myPrimitiveParameters) {

partInstance.setEntry(“inputexpr”, param, (String)
itemObject.get(param));

}

  - Our primitives have an additional (optional) section for selection
    imports. Each defined selection used in your geometry operations
    will be visible in the “Contribute to” drop-down menu unless you
    toggle each selection “off”. An example of how to “clean up” your
    selections imported is shown below:

// imports

// so that the program only imports selections that are used

partInstance.set(“selkeepnoncontr”, false);

// to selectively import the DOMAIN for whatever selection index 0 is in
myLabels (defined in im.labels in

// createCuffPartPrimitive()). To exclude, “off” instead of “on”.

partInstance.setEntry(“selkeepdom”, instanceID + “\_” +
myIM.get(myLabels\[0\] + “.dom”, “on”));

// to selectively import the BOUNDARY for whatever selection index 0 is
in myLabels (defined in im.labels

// in createCuffPartPrimitive()). To exclude, “off” instead of “on”.

partInstance.setEntry(“selkeepbnd”, instanceID + “\_” +
myIM.get(myLabels\[0\] + “.bnd”, “on”));

// to selectively import the POINT for whatever selection index 0 is in
myLabels (defined in im.labels

// in createCuffPartPrimitive()). To exclude, “off” instead of “on”.

partInstance.setEntry(“selkeeppnt”, instanceID + “\_” +
myIM.get(myLabels\[0\] + “.pnt”, “on”));

  - End the case for your new part instance with a “break;” (this is
    very important\!)

8\. (Step is optional, but recommended). Add your new part to
examples/parts/sandbox.mph. Simply save your sandbox.mph file as a
\*.mph, if you have not already, for future ability to assemble cuffs
using your new part in the COMSOL GUI.

##  Cuff Placement on Nerve

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

This section provides an overview of how the cuff is placed on the
nerve. The compute\_cuff\_shift() method within Runner (src/runner.py)
determines the cuff’s rotation around the nerve and translation in the
(x,y)-plane. The pipeline imports the coordinates of the traces for the
nerve tissue boundaries saved in
samples/\<sample\_index\>/slides/0/0/sectionwise2d/ which are, by
convention, shifted such that the centroid of the nerve is at the origin
(0,0) (i.e., nerve centroid from best-fit ellipse if nerve trace (n.tif)
is provided, inner or outer best-fit ellipse centroid for monofascicular
nerves without nerve trace). Importantly, the nerve sample cross section
is never moved from or rotated around the origin in COMSOL. By
maintaining consistent nerve location across all ***Model’s*** for a
***Sample,*** the coordinates in fibersets/ are correct for any
orientation of a cuff on the nerve.

ASCENT has different CuffShiftModes (i.e., “cuff\_shift” parameter in
***Model***) that control the translation of the cuff (i.e., “shift”
JSON Object in ***Model***) and default rotation around the nerve (i.e.,
“pos\_ang” in ***Model***). Runner’s compute\_cuff\_shift() method is
easily expandable for users to add their own CuffShiftModes to control
cuff placement on the nerve.

The default rotation and translation of the cuff are populated
automatically by the compute\_cuff\_shift() method in the “cuff” JSON
Object (“shift” and “rotate”) in ***Model*** based on sample morphology,
parameterization of the “preset” cuff, and the CuffShiftMode.

For “naïve” CuffShiftModes (i.e.,
“NAÏVE\_ROTATION\_MIN\_CIRCLE\_BOUNDARY”,
“NAÏVE\_ROTATION\_TRACE\_BOUNDARY”) the cuff is placed on the nerve
with rotation according to the parameters used to instantiate the cuff
from part primitives. If the user would like to rotate the cuff from
beyond this position, they may set the “add\_ang” parameter in
***Model***. For naïve CuffShiftModes, the cuff is shifted along the
vector from (0,0) in the direction of the “angle\_to\_contacts\_deg”
parameter in the “preset” JSON file.
“NAÏVE\_ROTATION\_MIN\_CIRCLE\_BOUNDARY” CuffShiftMode moves the cuff
toward the nerve until the nerve’s minimum radius enclosing circle is
within the distance of the “thk\_medium\_gap\_internal” parameter for
the cuff. “NAÏVE\_ROTATION\_TRACE\_BOUNDARY” CuffShiftMode moves the
cuff toward the nerve until the nerve’s outermost Trace (i.e., for
monofascicular nerve an inner or outer, and same result as
“NAÏVE\_ROTATION\_MIN\_CIRCLE\_BOUNDARY” for nerve’s with epineurium)
is within the distance of the “thk\_medium\_gap\_internal” parameter for
the cuff.

For “automatic” CuffShiftModes (i.e.,
“AUTO\_ROTATION\_MIN\_CIRCLE\_BOUNDARY”,
“AUTO\_ROTATION\_TRACE\_BOUNDARY”) the cuff is rotated around the
nerve based on the size and position of the nerve’s fascicle(s) before
the cuff is moved toward the nerve sample (**Fig. S21**). The point at
the intersection of the vector from (0,0) in the direction of the
“angle\_to\_contacts\_deg” parameter in the “preset” JSON file with
the cuff (i.e., cuff’s “center” in following text) is rotated to come
into contact with a specific location of the nerve/monofascicle’s
surface. Specifically, the center of the cuff is rotated around the
nerve to make (0,0), the center of the cuff, and ***Sample’s***
“fascicle\_centroid” (computed with Slide’s fascicle\_centroid()
method, which calculates the area and centroid of each inner and then
averages the inners’ centroids weighted by each inner’s area) colinear.
If the user would liketo rotate the cuff from beyond this position, they may set the
“add\_ang” parameter in ***Model***. The user may override the
default “AUTO” rotation of the cuff on the nerve by adding an
orientation mask (a.tif) to align a certain surface of the nerve sample
with the cuff’s center. “AUTO\_ROTATION\_MIN\_CIRCLE\_BOUNDARY”
CuffShiftMode moves the cuff toward the nerve until the nerve’s minimum
radius enclosing circle is within the distance of the
“thk\_medium\_gap\_internal” parameter for the cuff.
“AUTO\_ROTATION\_TRACE\_BOUNDARY” CuffShiftMode moves the cuff toward
the nerve until the nerve’s outermost Trace (i.e., for monofascicular
nerve an inner or outer, and same result as
“AUTO\_ROTATION\_MIN\_CIRCLE\_BOUNDARY” for nerve’s with epineurium)
is within the distance of the “thk\_medium\_gap\_internal” parameter for
the cuff.

The default z-position of each part along the nerve is defined in the
“preset” cuff JSON file by the expression assigned to the part
instance’s “Center” parameter (referenced to z = 0 at one end of the
model’s proximal cylindrical domain). However, if the user would like to
move the entire “preset” cuff along the length of the nerve, in the
“cuff” JSON Object within ***Model***, the user may change the “z”
parameter.

Since some cuffs are able to open in response to a nerve diameter larger
than the manufactured cuff’s inner diameter, they maybe be parameterized
as a function of “R\_in”. In this case, in the “preset” cuff JSON, the
“expandable” Boolean parameter is true. If the cuff is “expandable”
and the minimum enclosing diameter of the sample is larger than the
cuff, the program will modify the angle for the center of the cuff to
preserve the length of materials. If the cuff is not expandable and the
sum of the minimum enclosing circle radius of the sample and
“thk\_medium\_gap\_internal” are larger than the inner radius of the
cuff, an error is thrown as the cuff cannot accommodate the sample
morphology.

The inner radius of the cuff is defined within the list of “params” in
each “preset” cuff configuration file as “R\_in”, and a JSON Object
called “offset” contains a parameterized definition of any additional
buffer required within the inner radius of the cuff (e.g., exposed wire
contacts as in the Purdue.json cuff “preset”). Each key in the “offset”
JSON Object must match a parameter value defined in the “params” list of
the cuff configuration file. For each key in “offset”, the value is the
multiplicative coefficient for the parameter key to include in a sum of
all key-value products. For example, in Purdue.json:

"offset": {  
  "sep\_wire\_P": 1, // separation btw outer boundary of wire contact
and internal

// surface of insulator  
  "r\_wire\_P": 2 // radius of the wire contact’s gauge  
}

This JSON Object in Purdue.json will instruct the system to maintain
added separation between the internal surface of the cuff and the nerve
of:

\[(1)*sep\_ wire\_ P\ \  + (2)*r\_ wire\_ P\ \]

##  Fiberset

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Runner’s run() method first loads JSON configuration files for
***Sample***, ***Model***, and ***Sim*** into memory and instantiates a
Python Sample class. The Sample instance produces two-dimensional CAD
files that define nerve and fascicle tissue boundaries in COMSOL from
the input binary masks. The run() method also instantiates Python
Simulation classes using the ***Model*** and ***Sim*** configurations to
define the coordinates of “fibersets” where “potentials” are sampled in
COMSOL to be applied extracellularly in NEURON and to define the current
amplitude versus time stimulation waveform used in NEURON (“waveforms”).
The Simulation class is unique in that it performs operations both
before and after the program performs a handoff to Java for COMSOL
operations. Before the handoff to Java, each Simulation writes
**fibersets/** and **waveforms/** to file, and after the Java operations
are complete, each Simulation builds folders (i.e., n\_sims/), each
containing NEURON code and input data for simulating fiber responses for
a single ***Sample***, ***Model***, fiberset, waveform, and contact
weighting. Each instance of the Simulation class is saved as a Python
object using Saveable, which is used for resuming operations after the
handoff() method to Java is completed.

Within the write\_fibers() method of the Python Simulation class, the
Python Fiberset class is instantiated with an instance of the Python
Sample class, ***Model***, and ***Sim***. Fiberset’s generate() method
creates a set of (x,y,z)-coordinates for each Fiberset defined in
***Sim***. The (x,y)-coordinates in the nerve cross section and
z-coordinates along the length of the nerve are saved in **fibersets/**.

Fiberset’s method \_generate\_xy() (first character being an underscore
indicates intended for use only by the Fiberset class) defines the
coordinates of simulated fibers in the cross section of the nerve
according to the “xy\_parameters” JSON Object in ***Sim***. The pipeline
defines (x,y)-coordinates of the fibers in the nerve cross section
according to the user’s selection of sampling rules (CENTROID,
UNIFORM\_DENSITY, UNIFORM\_COUNT, and WHEEL); the pre-defined modes for
defining fiber locations are easily expandable. To add a new mode for
defining (x,y)-coordinates, the user must add a “FiberXYMode” in
src/utils/enums.py and add an IF statement code block in
\_generate\_xy() containing the operations for constructing “points”
(List\[Tuple\[float\]\]). The user must add the parameters to define how
fibers are placed in the nerve within the “xy\_parameters” JSON Object
in ***Sim***. In ***Sim***, the user may control the “plot” parameter
(Boolean) in the “fibers” JSON Object to create a figure of fiber
(x,y)-coordinates on the slide. Alternatively, the user may plot a
Fibserset using the plot\_fiberset.py script.

Fiberset’s private method \_generate\_z() defines the coordinates of the
compartments of simulated fibers along the length of the nerve based on
global parameters in config/system/fiber\_z.json and simulation-specific
parameters in the “fibers” JSON Object in ***Sim*** (i.e., “mode”,
“diameter”, “min”, “max”, and “offset”).

##  Simulation Protocols

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

Fiber response to electrical stimulation is computed by applying
electric potentials along the length of a fiber from COMSOL as a
time-varying signal in NEURON. The stimulation waveform, saved in a
n\_sim’s data/inputs/ directory as waveform.dat, is unscaled (i.e., the
maximum current magnitude at any timestep is +/-1), and is then scaled
by the current amplitude RunSim to either simulate fiber thresholds of
activation or block with a binary search algorithm, or response to set
amplitudes.

###  Binary Search

In searching for activation thresholds (i.e., the minimum stimulation
amplitude required to generate a propagating action potential) or block
thresholds (i.e., the minimum stimulation amplitude required to block
the propagation of an action potential) in the pipeline, the NEURON code
uses a binary search algorithm.

The basics of a binary search algorithm are as follows. By starting with
one value that is above threshold (i.e., upper bound) and one value that
is below threshold (i.e., lower bound), the program tests the midpoint
amplitude to determine if it is above or below threshold. If the
midpoint amplitude is found to be below threshold, the midpoint
amplitude becomes the new lower bound. However, if the midpoint
amplitude is found to be above threshold, the midpoint amplitude becomes
the new upper bound. At each iteration of this process, half of the
remaining amplitude range is removed. The process is continued until the
termination criteria is satisfied (e.g., some threshold resolution
tolerance is achieved). The average performance of a binary search
algorithm is \(Ο(\log\left( n \right))\) where n is the number of
elements in the search array (i.e., linearly spaced range of
amplitudes).

In the pipeline, the binary search protocol parameters (i.e., activation
or block criteria, threshold criteria, method for searching for starting
upper- and lower bounds, or termination criteria) are contained in the
“protocol” JSON Object within ***Sim***.

###  Activation Threshold Protocol

The pipeline has a NEURON simulation protocol for determining thresholds
of activation of nerve fibers in response to extracellular stimulation.
Threshold amplitude for fiber activation is defined as the minimum
stimulation amplitude required to initiate a propagating action
potential. The pipeline uses a binary search algorithm to converge on
the threshold amplitude. Current amplitudes are determined to be above
threshold if the stimulation results in at least n\_AP propagating
action potentials detected at 75% of the fiber’s length (note: location
can be specified by user with “ap\_detect\_location” parameter in
***Sim***). The parameters for control over the activation threshold
protocol are found in ***Sim*** within the “protocol” JSON Object.

###  Block Threshold Protocol

The pipeline has a NEURON simulation protocol for determining block
thresholds for nerve fibers in response to extracellular stimulation.
Threshold amplitude for fiber block is defined as the minimum
stimulation amplitude required to block a propagating action potential.
The simulation protocol for determining block thresholds starts by
delivering the blocking waveform through the cuff. After a user-defined
delay during the stimulation onset period, the protocol delivers a test
pulse (or a train of pulses if the user chooses) where the user placed
it (see “ind” parameter in ***Sim*** within the “intracellular\_stim”
JSON Object), near the proximal end. The code checks for action
potentials near the distal end of the fiber (see “ap\_detect\_location”
parameter in ***Sim*** within the “threshold” JSON Object). If at least
one action potential is detected, then transmission of the test pulse
occurred (i.e., the stimulation amplitude is below block threshold).
However, the absence of an action potential indicates block (i.e., the
stimulation amplitude is above block threshold). The pipeline uses a
binary search algorithm to converge on the threshold amplitude. The
parameters for control over the block threshold protocol are found in
***Sim*** within the “protocol” JSON Object.

The user must be careful in setting the initial upper and lower bounds
of the binary search for block thresholds. Especially for small diameter
myelinated fibers, users must be aware of and check for re-excitation
using a stimulation amplitude sweep (*10*).

###  Response to Set Amplitudes

Alternatively, users may simulate the response of nerve fibers in
response to extracellular stimulation for a user-specified set of
amplitudes. The “protocol” JSON Object within ***Sim*** contains the set
of amplitudes that the user would like to simulate.

##  Making Geometries in COMSOL (Part Class)

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

###  Part.createEnvironmentPartPrimitive()

The createEnvironmentPartPrimitive() method in Java
(src/model/Part.java) creates a “part” within the “Geometry Parts” node
of the COMSOL “model” object to generalize the cylindrical medium
surrounding the nerve and electrode. Programmatically selecting domains
and surfaces in COMSOL requires that geometry operations be contributed
to “selections” (csel\<\#\>). In this simple example of a part
primitive, the im.labels String\[\] contains the string “MEDIUM” which
is used to label the COMSOL selection (csel\<\#\>) for the medium domain
by association with an IdentifierManager. When the geometry of the
primitive is built, the resulting medium domain’s csel\<\#\> can be
accessed instead with the key “MEDIUM” in the IdentifierManager, thereby
improving readability and accessibility when materials and boundary
conditions are assigned in the createEnvironmentPartInstance() method.
Furthermore, if the operations of a part primitive are modified, the
indexing of the csel\<\#\> labels are automatically handled.

###  Part.createCuffPartPrimitive()

The createCuffPartPrimitive() method in Java (src/model/Part.java) is
analogous to createEnvironmentPartPrimitive(), except that it contains
the operations required to define cuff part geometries, which are
generally more complex. Examples of cuff part primitives include
standard geometries for contact conductors (e.g., Ribbon Contact
Primitive, Wire Contact Primitive, Circle Contact Primitive, and
Rectangular Contact Primitive), cuff insulation (e.g., Tube Cuff), cuff
fill (e.g., saline, mineral oil), and specific interactions of a cuff
insulator and electrode contact (e.g., LivaNova-inspired helical coil)
(**Fig. S19**, **Fig. S20**).

###  Part Instances

Part instances are a COMSOL Geometry Feature (“pi\<\#\>”) in the
“Geometry” node based on user-defined input parameters stored in
***Model*** and default parameters for “preset” cuffs. A part instance
is an instantiation of a part primitive previously defined in the COMSOL
“model” object and will take specific form based on its input
parameters.

#### Part.createEnvironmentPartInstance()

The createEnvironmentPartInstance() method in Java creates a “part
instance” in COMSOL’s “Geometry” node based on a primitive previously
defined with createEnvironmentPartPrimitive(). This method just applies
to building the surrounding medium. The method takes inputs, with data
types and examples in parentheses: instanceID (String: “pi\<\#\>”),
instanceLabel (String: “medium”), mediumPrimitiveString (String: Key for
the medium part stored in the identifierManager), an instance of
ModelWrapper, and ***Model*** as a JSON Object. Within the “medium” JSON
Object in ***Model***, the parameters required to instantiate the
environment part primitive are defined.

#### Part.createCuffPartInstance()

The createCuffPartInstance() method in Java is analogous to
createEnvironmentPartInstance(), but it is used to instantiate cuff part
geometries. We decided to separate these methods since all products of
createCuffPartInstance() will be displaced and rotated by the same cuff
shift (x,y,z) and rotation values.

##  ModelWrapper Class

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The ModelWrapper class in Java takes inputs of the ASCENT\_PROJECT\_PATH
(env.json) and a list of ***Run*** paths. ModelWrapper contains a COMSOL
“model” object, model source directory (String), model destination
directory (String), an “IdentifierManager”, and HashMaps with key-value
pairs linking COMSOL domains to unions of domains. ModelWrapper has
accessor methods getModel() for retrieving the model object, getRoot()
for retrieving the project path’s root String, and getDest() for
retrieving the default saving destination String. ModelWrapper also has
mutator methods for changing an instance’s root String (setRoot()) and
default saving destination String (setDest()).

ModelWrapper’s main() method starts an instance of COMSOL and loads
***Run***, ***Sample***, ***Model***, and ***Sim*** configurations as
JSON Objects into memory. We developed Java class JSONio for reading and
writing JSON Objects to file.

Since each ***Run*** contains a list of ***Model*** and ***Sim***
configurations for a single ***Sample*** (note: n\_sims/ are created for
all combinations of ***Model*** and ***Sim*** for the ***Sample*** in a
***Run***), ModelWrapper iterates over ***Model*** configurations (e.g.,
different cuff electrodes or material assignments) to define the FEM
geometry, mesh, assign boundary conditions and physics, and solve. The
resulting FEM potentials are obtained for 1 mA applied to one of the
electrode contacts while the electric potential on the other contacts is
floating (i.e., condition of continuity); this is repeated for each
contact to define the “bases” of the solution space (*41*). For each
***Sim***, the program then creates a superposition of the “bases” for
extracellular potentials at the coordinates defined in **fibersets/ and
ss\_coords/ (i.e., the coordinates along the length of the nerve used to
“super-sample” potentials for later creating potentials/ without the
need for COMSOL)**. We wrote the code such that the program will
continue with creating potentials/, **ss\_bases/ (i.e., the potentials
along the length of the nerve corresponding 1:1 to the coordinates saved
in ss\_coords/, which are added together according to the contact
weighting defined by “active\_srcs” in *Sim* to create potentials/ for
specific fiber models),** and NEURON simulations for any remaining
***Model*** indices even if the processes for a single ***Model***
fails. For each ***Model***, the program appends a Boolean to
“models\_exit\_status” in ***Run*** (true if successful, false if not
successful).

##  Control of Medium Surrounding Nerve and Cuff Electrode

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The medium surrounding the nerve and cuff electrode (e.g., fat, skeletal
muscle) must contain a “proximal” domain, which runs the full length of
the nerve, and may optionally include a “distal” domain. The
parameterization for the geometry of the “proximal” and “distal” domains
is shown below in **Fig. S22**. For details on how to define the
“proximal” and “distal” domain geometries and meshing parameters, see
model.json.

##  Java Utility Classes

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

###  IdentifierManager

In working with highly customized COMSOL FEMs, we found it convenient to
abstract away from the underlying COMSOL indexing to improve code
readability and enable scalability as models increase in geometric
complexity. We developed a class named IdentifierManager that allows the
user to assign their own String to identify a COMSOL geometry feature
tag (e.g., wp\<\#\>, cyl\<\#\>, rev\<\#\>, dif\<\#\>) or selection
(i.e., csel\<\#\>).

We use IdentifierManagers to name and keep track of identifier labels
within a PartPrimitive. IdentifierManagers assigning tags for products
of individual operations to a unique “pseudonym” in
[HashMaps](https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html)
(<https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html>) as
a key-value pair. Additionally, we assign resulting selections
(“csel\<\#\>”) to meaningful unique pseudonyms to later assign to
meshes, materials, or boundary conditions.

We keep a running total for tags of IdentifierStates (i.e., the total
number of uses of an individual COMSOL tag) and HashMap of
IdentifierPseudonyms (i.e., a HashMap containing key (pseudonym) and
value (COMSOL tag, e.g., “wp1”)).

IdentifierManager has a method next() which takes inputs of a COMSOL tag
(e.g., wp, cyl, rev, dif) or selection (i.e., csel) without its index
and a user’s unique pseudonym String. The method appends the next index
(starting at 1) to the COMSOL tag or selection and puts the COMSOL tag
or selection and associated pseudonym in the IdentifierPseudonyms
HashMap. The method also updates the IdentifierStates HashMap total for
the additional instance of a COMSOL tag or selection.

To later reference a COMSOL tag or selection, IdentifierManager has a
get() method which takes the input of the previously assigned pseudonym
key and returns the COMSOL tag or selection value from the
IdentifierPseudonyms HashMap.

To accommodate mesh recycling (see ModelSearcher below), we save a
COMSOL model’s IdentifierManagers to later access selections for
updating model materials and physics. Therefore, we developed
IdentifierManager methods toJSONObject() and fromJSONObject() which
saves an IdentifierManager to a JSON file and loads an IdentifierManager
into Java from a JSON Object, respectively.

###  JSONio

JSONio is a convenient Java class used for reading and writing JSON
Objects to file. The read() method takes an input String containing the
file path to read and returns a JSON Object to memory. The write()
method takes an input String containing the file path for the saving
destination and a JSON Object containing the data to write to file.

###  ModelSearcher

The ModelSearcher class in Java is used to look for previously created
FEM meshed geometries that can be repurposed. For example, if
***Model*** configurations differ only in their material properties or
boundary conditions and the previous ***Model’s*** \*.mph file with the
mesh (i.e., mesh.mph) was saved, then it is redundant to build and mesh
the same model geometry for a new ***Model*** configuration. The methods
of the ModelSearcher class can save enormous amounts of computation time
in parameter sweeps of ***Model if the mesh can be recycled***. The user
is unlikely to interface directly with this method as it operates behind
the scenes, but if the user adds new parameter values to ***Model***,
then the user must also add those values to
config/templates/mesh\_dependent\_model.json to indicate whether the
added parameter value needs to match between FEMs to recycle the mesh
(explained further below). Generally, changes in geometry or meshing
parameters need to match, but changes in material properties or boundary
conditions do not, since they do not change the FEM geometry.

Specifically, this class compares ***Model*** configurations to
determine if their parameters are compatible to repurpose the geometry
and mesh from a previously generated COMSOL model using the meshMatch()
method. The meshMatch() method takes the inputs of a reference JSON
(i.e., config/templates/mesh\_dependent\_model.json) containing
conditions for compatibility and a JSON Object for each of two
***Model*** configurations to compare. The parameter keys correspond
one-to-one in ***Model*** and mesh\_dependent\_model.json. However, in
mesh\_dependent\_model.json, rather than numerical or categorical values
for each parameter key, the keys’ values are a Boolean indicating if the
values between two ***Model*** configurations must be identical to
define a “mesh match”. For two ***Model*** configurations to be a match,
all parameters assigned with the Boolean true in
mesh\_dependent\_model.json must be identical. ***Model***
configurations that differ only in values for parameters that are
assigned the Boolean false are considered a mesh match and do not
require that the geometry be re-meshed.

In the class’s searchMeshMatch() method, the program looks through all
***Model*** configurations under a given ***Sample*** and applies the
meshMatch() method. If a ***Model*** match is found, searchMeshMatch
returns a Match class, which is analogous to the ModelWrapper class,
using the path of the matching ***Model*** with the fromMeshPath()
method.

##  Data Interchange Between COMSOL and NEURON

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The user is unlikely to interface directly with ModelWrapper’s
extractAllPotentials() method in Java as it operates behind the scenes.
The method takes input arguments for the project path and a run path.
Using the run path, the method loads ***Run,*** and constructs lists of
***Model*** and ***Sim*** for which it will call extractPotentials() for
each fiberset and contact weighting. COMSOL is expecting a (3 ⨉ *n*)
matrix of coordinates (Double\[3\]\[n\]), defining the
(x,y,z)-coordinates for each of *n* points.

The Java COMSOL API methods setInterpolationCoordinates() and getData()
for a model object are fast compared to the time for a machine to load a
COMSOL “model” object to memory from file. Therefore, the
extractAllPotentials() method is intentionally configured to minimize
the number of times a “basis” COMSOL “model” object is loaded into
memory. We accomplish this by looping in the following order:
***Model***, bases, ***Sims***, fibersets (i.e., groups of fibers with
identical geometry/channels, but different (x,y)-locations and/or
longitudinal offsets), then fibers. With this approach, we load each
COMSOL “model” object only once (i.e., \*.mph members of bases/). Within
the loop, the extractPotentials() method constructs the bases
(double\[basis index\]\[sim index\]\[fiberset index\]\[fiber index\])
for each model (units: Volts). With the bases in memory, the program
constructs the potentials for inputs to NEURON by combining bases by
their contact weights and writes them to file within **potentials/ (or
ss\_bases/)**, which mirrors **fibersets/** (or ss\_coords/) in
contents.

##  Python Simulation Class

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

###  (Pre-Java)

The user is unlikely to interface directly with Simulation’s
resolve\_factors() method as it operates behind the scenes. The method
searches through ***Sim*** for lists of parameters within the “fibers”
and “waveform” JSON Objects until the indicated number of dimensions
(“n\_dimensions” parameter in ***Sim***, which is a handshake to
prevent erroneous generation of NEURON simulations) has been reached.
The parameters over which the user has indicated to sweep in ***Sim***
are saved to the Simulation class as a dictionary named “factors” with
the path to each parameter in ***Sim***.

The Python Waveform class is configured with ***Sim, which contains***
all parameters that define the Waveform. Since FEMs may have
frequency-dependent conductivities, the parameter for frequency of
stimulation is optionally defined in ***Model (for frequency-dependent
material conductivities)***, but the pulse repetition frequency is
defined in ***Sim as “pulse\_repetition\_freq***”. The
write\_waveforms() method instantiates a Python Waveform class for each
“wave\_set” (i.e., one combination of stimulation parameters).

###  (Post-Java)

The unique combinations of ***Sim*** parameters are found with a
Cartesian product from the listed values for individual parameters in
***Sim***: Waveforms ⨉ Src\_weights ⨉ Fibersets. The pipeline manages
the indexing of simulations. For ease of debugging and inspection, into
each n\_sim/ directory we copy in a modified “reduced” version of
***Sim*** with any lists of parameters replaced by the single list
element value investigated in the particular n\_sim/ directory.

The Simulation class loops over ***Model*** and ***Sim*** as listed in
***Run*** and loads the Python “sim.obj” object saved in each simulation
directory (sims/\<sim index\>/) prior to Python’s handoff() to Java.
Using the Python object for the simulation loaded into memory, the
Simulation class’s method build\_n\_sims() loops over the
master\_product\_index (i.e., waveforms ⨉ (src\_weights ⨉ fibersets)).
For each master\_product\_index, the program creates the n\_sim file
structure (sims/\<sim index\>/n\_sims/\<n\_sim index\>/data/inputs/ and
sims/\<sim index\>/n\_sims/\<n\_sim index\>/data/outputs/).
Corresponding to the n\_sim’s master\_product\_index, files are copied
into the n\_sim directory for a “reduced” ***Sim***, stimulation
waveform, and fiber potentials. Additionally, the program writes a HOC
file (i.e., “launch.hoc”) containing parameters for and a call to our
Wrapper.hoc file using the Python HocWriter class.

To conveniently submit the n\_sim directories to a computer cluster, we
created methods within Simulation named export\_n\_sims(),
export\_run(), and export\_neuron\_files(). The method export\_n\_sims()
copies n\_sims from our native hierarchical file structure to a target
directory as defined in the system env.json config file by the value for
the “ASCENT\_NSIM\_EXPORT\_PATH” key. Within the target directory, a
directory named n\_sims/ contains all n\_sims. Each n\_sim is renamed
corresponding to its sample, model, sim, and master\_product\_index
(\<sample\_index\>\_\<model\_index\>\_\<sim\_index\>\_\<master\_product\_index\>)
and is therefore unique. Analogously, export\_run() creates a copy of
**Run** within the target directory in a directory named runs/. Lastly,
export\_neuron\_files() is used to create a copy of the NEURON \*.hoc
and \*.mod files in the target directory in directories named
“HOC\_Files” and “MOD\_Files”, respectively.

##  NEURON launch.hoc

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The launch.hoc file defines the parameters and simulation protocol for
modeling fiber response to electrical stimulation in NEURON and is
automatically populated based on parameters in ***Model*** and
***Sim***. The launch.hoc file is created by the HocWriter class.
Parameters defined in launch.hoc span the categories of: environment
(i.e., temperature from ***Model***), simulation time (i.e., time step,
duration of simulation from ***Sim***), fiber parameters (i.e., flags
for fiber geometry and channels, number of fiber nodes from ***Model***,
***Sim***, and config/system/fiber\_z.json), intracellular stimulation
(i.e., delay from start of simulation, amplitude, pulse duration, pulse
repetition frequency from ***Sim***), extracellular stimulation (i.e.,
path to waveform file in n\_sim/ folder which is always
data/inputs/waveform.dat), flags to define the model parameters that
should be recorded (i.e., Vm(t), Gating(t), Vm(x), Gating(x) from
***Sim***), the locations at which to record the parameters (nodes of
Ranvier for myelinated axons from ***Sim***), and parameters for the
binary search for thresholds (i.e., activation or block protocol,
initial upper and lower bounds on the stimulation amplitude for the
binary search, and threshold resolution for the binary search from
***Sim***). The launch.hoc file loads Wrapper.hoc which calls all NEURON
procedures. The launch.hoc file is created by the Python HocWriter
class, which takes inputs of the ***Sim*** directory, n\_sim directory,
and an exception configuration. When the HocWriter class is
instantiated, it automatically loads the fiber\_z.json configuration
file which contains all associated flags, parameters, and rules for
defining a fiber’s geometry and channel mechanisms in NEURON.

##  NEURON Wrapper.hoc

**Note to Editor: upon publication, this appendix will be published to
an online GitLab wiki**

The Wrapper.hoc file coordinates all program operations to create a
biophysically realistic discrete cable fiber model, simulate the fiber’s
response to extracellular and intracellular stimulation, and record the
response of the fiber. For each fiber simulated in NEURON, outputs are
saved to \<**n\_sim\_index\>/data/outputs/**. For simulations running an
activation or block threshold protocol, data outputs include threshold
current amplitudes. For simulation of fiber response to set amplitudes,
the user may save state variables at each compartment in NEURON to file
at discrete times and/or locations.

###  Create Fiber Model 

Based on the flag for “fiber\_type” set in launch.hoc (associated by a
fiber type parameter in fiber\_z.json and FiberGeometryMode),
Wrapper.hoc loads the corresponding template for defining fiber geometry
discretization, i.e., “GeometryBuilder.hoc” for myelinated fibers and
“cFiberBuilder.hoc” for unmyelinated fibers. For all fiber types, the
segments created and connected in NEURON have lengths that correspond to
the coordinates of the input potentials.

###  Intracellular Stimulus

For simulations of block threshold, an intracellular test pulse is
delivered at one end of the fiber to test if the cuff electrode (i.e.,
placed between the intracellular stimulus and the site of detecting
action potentials) is blocking action potentials. The intracellular
stimulation parameters are defined in ***Sim*** and are defined as
parameters in NEURON within the launch.hoc file. The parameters in
***Sim*** control the pulse delay, pulse width, pulse repetition
frequency, pulse amplitude, and node/section index of the intracellular
stimulus. For simulating activation thresholds, the intracellular
stimulation amplitude should be set to zero.

###  Extracellular Stimulus

To simulate response of individual fibers to electrical stimulation, we
use NEURON’s extracellular mechanisms to apply the electric potential
from COMSOL at each segment of the cable model as a time-varying signal.
We load in the stimulation waveform from a n\_sim’s data/inputs/
directory using the VeTime\_read() procedure within
ExtracellularStim\_Time.hoc. The saved stimulation waveform is unscaled,
meaning the maximum current magnitude at any timestep is +/-1.
Analogously, we read in the potentials for the fiber being simulated
from data/inputs/ using the VeSpace\_read() procedure within
ExtracellularStim\_Space.hoc.

###  Recording

The NEURON simulation code contains functionality ready to record and
save to file the values of state variables at discrete spatial locations
for all times and/or at discrete times for all spatial locations (i.e.,
nodes of Ranvier for myelinated fibers or sections for unmyelinated
fibers) for applied extracellular potential, intracellular stimulation
amplitude, transmembrane potential, and gating parameters using
Recording.hoc. The recording tools are particularly useful for
generating data to troubleshoot and visualize simulations.

##  RunSim

Our procedure RunSim is responsible for simulating the response of the
model fiber to intracellular and extracellular stimulation. Before the
simulation starts, the procedure adds action potential counters to look
for a rise above a threshold transmembrane potential.

So that each fiber reaches a steady-state before the simulation starts,
the RunSim procedure initializes the fiber by stepping through large
time steps with no extracellular potential applied to each compartment.
RunSim then loops over each time step, and, while updating the value of
extracellular potential at each fiber segment, records the values of
flagged state variables as necessary.

At the end of RunSim’s loop over all time steps, if the user is
searching for threshold current amplitudes, the method evaluates if the
extracellular stimulation amplitude was above or below threshold, as
indicated by the presence or absence of an action potential for
activation and block thresholds, respectively.

##  FindThresh

The procedure FindThresh performs a binary search for activation and
block thresholds.

##  Save Outputs to File

At the end of the NEURON simulation, the program saves state variables
as indicated with saveflags, CPU time, and threshold values. Output
files are saved to the data/outputs/ directory within its n\_sim folder.

![Inline image](uploads/c4e1209883229cff32a21cdf0999e0de/Picture2_CrossSection1.jpg)
**Fig. S1.**

Inputs to define individual-specific rat nerve for ASCENT validation with Sim4Life. Raw histology image (r.tif), segmented histology (i.tif), and scalebar (s.tif) of a rat cervical vagus nerve sample that served as inputs to define the cross section of the nerve in the FEM.

![Inline image](uploads/e276681caea4240d2ef5d78de21ab87c/Picture3_Cuff1.jpg)
**Fig. S2.**

FEM of a rat cervical vagus nerve sample instrumented with a bipolar cuff electrode.

![Inline image](uploads/3209b7b1f369a70a973385b635c801c9/Picture4.jpg)
**Fig. S3.**

Comparison of activation thresholds for the rat cervical vagus nerve implementation in ASCENT and Sim4Life.

![Inline image](uploads/2869942c6f0a8197e76ff97b8ad0133b/Picture5.jpg)
**Fig. S4.**

Mock morphology inputs to the define tissue boundaries for a multifascicular dummy nerve for validation with Sim4Life. Scale bar is 100 µm long. The nerve is a perfect circle (diameter = 250 µm, centered at (x,y)=(0,0) µm). The inners are also perfect circles: (1) diameter = 50 µm, centered at (x,y)=(40,50) µm, (2) diameter = 60 µm, centered at (x,y)=(-50,0) µm, and (3) diameter = 80 µm, centered at (x,y)=(20,-60) µm.

![Inline image](uploads/d4f2a7230a6f0faab591489c9348ed94/Picture6.jpg)
**Fig. S5.**

FEM of a multifascicular nerve sample instrumented with a bipolar cuff electrode.

![Inline image](uploads/67640d7375fb580ad81d634bc6a35a3e/Picture7.jpg)
**Fig. S6.**

Raw histology image (r.tif), segmented inners (i.tif), segmented nerve (n.tif), and scale bar (s.tif) of a human cervical vagus nerve sample that served as inputs to define the cross section of the nerve in the FEM for validation with Sim4Life.

![Inline image](uploads/df72ab32fc2b5f2b5376152462bdbeab/Picture8.jpg)
**Fig. S7.**

FEM of a human cervical vagus nerve sample instrumented with a LivaNova cuff electrode.

![Inline image](uploads/1ae32183e066904af0ab2b04e6a76d6d/Picture9.jpg)
**Fig. S8.**

Parameterized modes to define fiber locations in nerve cross section. Types of FiberXYMode defining the (x,y)-coordinates of the fiber locations in the nerve cross section. The parameters needed to define the (x,y)-coordinates for each “FiberXYMode” are listed beneath each panel. Note that for “Uniform Density”, the fibers can populate the nerve using either a “bottom_up” (i.e., “top_down” = false) or “top_down” approach, which require distinct parameters.

![Inline image](uploads/a6a78137d7b8cac885644942cc3a2d4b/Picture10.jpg)

**Fig. S9.**
Parameterized definitions of conventional waveforms included in the ASCENT pipeline. Users can also define custom waveforms.

![Inline image](uploads/f494c4342a397b94f92dacb2418b8e1e/Picture11.jpg)

**Fig. S10.**
Comparison of our piecewise polynomial fits to published MRG fiber parameters compared to the Bucksot et al. 2019’s interpolation(11). Single quadratic fits were used for all parameters except for internode length, which has a linear fit below 5.643 µm (using MRG data at 2 and 5.7 µm) and a single quadratic fit at diameters greater than or equal to 5.643 µm (using MRG data >= 5.7 µm); 5.643 µm is the fiber diameter at which the linear and quadratic fits intersected. The fiber diameter is the diameter of the myelin. “Paranode 1” is the MYSA section, “paranode 2” is the FLUT section, and “internode” is the STIN section. The axon diameter is the same for the node of Ranvier and MYSA (“node diameter”), as well as for the FLUT and STIN (“axon diameter”). The node and MYSA lengths are fixed at 1 and 3 μm, respectively, for all fiber diameters.

![Inline image](uploads/9baecd20e1604f988861fb36945ab50d/Picture12.jpg)

**Fig. S11.**
Piecewise polynomial fits to published MRG fiber parameters. Single quadratic fits were used for all parameters except for internode length, which has a linear fit below 5.643 µm (using MRG data at 2 and 5.7 µm) and a single quadratic fit at diameters greater than or equal to 5.643 µm (using MRG data >= 5.7 µm); 5.643 µm is the fiber diameter at which the linear and quadratic fits intersected. The fiber diameter is the diameter of the myelin. “Paranode 1” is the MYSA section, “paranode 2” is the FLUT section, and “internode” is the STIN section. The axon diameter is the same for the node of Ranvier and MYSA (“node diameter”), as well as for the FLUT and STIN (“axon diameter”). The node and MYSA lengths are fixed at 1 and 3 μm, respectively, for all fiber diameters.

![Inline image](uploads/0f81dcebee604a443aeaac6c13b2325c/Picture13.jpg)

**Fig. S12.**
Comparison of thresholds between the originally published models and the interpolation of the MRG fiber diameters (evaluated at the original diameters). Thresholds are expected to vary between the originally published models and the interpolated fiber geometries given their slightly different ultrastructure parameters (Fig. S10). Used original MRG thresholds as reference.

![Inline image](uploads/99665495c70d91756ac80b8d9ee13a35/Picture14.jpg)

**Fig. S13.**
Convergence of FEM model dimensions and mesh density for 2 and 10 μm myelinated MRG fibers modeled in a rat cervical vagus nerve.

![Inline image](uploads/e675a31c0bf2bda687c6d696fa145c0c/Picture15.jpg)

**Fig. S14.**
ASCENT pipeline file structure in the context of Sample (blue), Model (green), and Sim (purple) configurations. See Supplementary Materials for descriptions of JSON configuration files and their contents, including the syntax and data types of the key-value parameter pairs.

![Inline image](uploads/1c83c0b093212df340597c3339d9023b/Picture16.jpg)

**Fig. S15.**
Snapshots at 0%, 50%, and 100% (left-to-right) of the deformation process powered by the pygame package (53). The deformation process is shown for two minimum fascicle separation constraints: 10 µm (top row) and 20 µm (bottom row). The geometry at 0% deformation is shown after the fascicles have been spread out to the minimum separation constraint.

![Inline image](uploads/31a429e9458ddd4b07295fe678ea8d97/Picture17.jpg)

**Fig. S16.**
Micro-Leads cuff measurements taken for 200, 300, and 400 µm inner diameter cuffs. Inner diameter (ID) displacement is defined from the center of the circle of the outer diameter (OD) to the center of the semi-circle for the inner diameter.

![Inline image](uploads/747bd48c061bdcb72a15ec008a31009c/Picture18.jpg)

**Fig. S17.**
Micro-Leads cuff measurements taken for 100 µm inner diameter cuffs. Inner diameter (ID) displacement is defined from the center of the circle of the outer diameter (OD) to the center of the semi-circle for the inner diameter.

![Inline image](uploads/140d3e9696048ceabd3321cc26941efc/Picture19.jpg)

**Fig. S18.**
Examples of “preset” cuffs commonly used in preclinical and clinical studies. Cuffs are assembled using part primitives from Fig. S19 and Fig. S20. Custom cuff electrodes can be created from existing or new part primitives.

![Inline image](uploads/c2cd14737ce3bdbedeac561077c74118/Picture20.jpg)

**Fig. S19.**
Library of parts for electrode contacts. In the top two panels, “circle material” and “rectangle material” indicate that the contact’s dimensions refer to the length of the materials, rather than the dimension of the contact when it is bent to wrap around the circular inner diameter of the cuff. The dimensions “_thk” refer to the contact thickness. The dimensions “_recess” refer to the thickness of the domain created if the contact is recessed into the cuff.

![Inline image](uploads/16509aa8d3e7a42767b3f8878102a655/Picture21.jpg)

**Fig. S20.**
Library of parts for cuffs. Parameters “U(t)_shift_x” and “U(t)_shift_y” change how the insulating material is centered around the inner diameter of the cuff as shown by the orange annotation.

![Inline image](uploads/01a27546f96467d15bdf091a13ff5f28/Picture22.jpg)

**Fig. S21.**
“AUTO_ROTATION” mode for cuff placement on nerve. Demonstration of cuff placement on a multifascicular nerve (top) and a monofascicular nerve without epineurium (bottom) with the same “preset” cuff (Purdue.json) for three different cuff rotations using the “AUTO_ROTATION_TRACE_BOUNDARY” CuffShiftMode. The cuff rotations are different in the top and bottom rows since the point on the surface of the nerve sample closest to the most endoneurium is unique to each sample (black arrows). Additional angles of rotation were applied to the cuff directly using the “add_ang” parameter in the Model’s “cuff” JSON Object (red arrows).

![Inline image](uploads/2019a527f15dc364c132f95ade650b12/Picture23.jpg)

**Fig. S22.**
Depiction of parameterized control over dimensions and placement of surrounding medium domains. The user must define a “proximal” domain, and may optionally define a “distal” domain for independent assignment of meshing parameters for the site of stimulation from the rest of the FEM. The “proximal” domain runs the full length of the nerve and is anchored at (0,0,0). The distal domain’s radius and length may be independently assigned, and the entire distal domain may be shifted (“shift”: (x, y, z)). Having a proximal domain that is overly voluminous can significantly decrease COMSOL meshing efficiency and even, rarely, cause errors. At all costs, avoid having a proximal or distal domain whose boundary intersects with a geometry (other than the nerve ends, which are by definition at the longitudinal boundaries of the proximal domain) or the boundary of other geometries (e.g., the cuff-nerve boundary); this will likely create a meshing error.

**Table S1.**

Conductivity values for FEM of rat cervical vagus nerve. These values
were also used in multifascicular nerve model and human model
verifications.

<table>
<thead>
<tr class="header">
<th><strong>Parameter</strong></th>
<th><strong>Application</strong></th>
<th><strong>Resistivity</strong> Ω-m</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Endoneurium</td>
<td>Within each fascicle</td>
<td><p>1.75 longitudinal</p>
<p>6 radial (rat and human)</p>
<p>12 radial (multifascicular dummy model)</p></td>
</tr>
<tr class="even">
<td>Saline</td>
<td>Cylindrical shell between the nerve and cuff</td>
<td>1/1.76</td>
</tr>
<tr class="odd">
<td>Platinum</td>
<td>For both contacts</td>
<td>1/(9.43*10<sup>6</sup>)</td>
</tr>
<tr class="even">
<td>Silicone</td>
<td>For electrode body</td>
<td>10<sup>12</sup></td>
</tr>
<tr class="odd">
<td>Muscle</td>
<td>Used for the surrounding “medium”: Everything outside of the nerve and cuff, other than the saline layer between the nerve and cuff</td>
<td><p>1/0.35 longitudinal</p>
<p>1/0.086 radial</p></td>
</tr>
<tr class="even">
<td>Epineurium</td>
<td>Within the nerve around each fascicle</td>
<td>6.3</td>
</tr>
<tr class="odd">
<td>Encapsulation</td>
<td>Between cuff and nerve, and immediately surrounding cuff</td>
<td>6.3</td>
</tr>
</tbody>
</table>

**Table S2.**

Boundary conditions used in FEM of rat cervical vagus nerve,
multifascicular dummy nerve, and human cervical vagus nerve.

<table>
<thead>
<tr class="header">
<th><strong>Parameter</strong></th>
<th><strong>Setting</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Current conservation</td>
<td>All domains</td>
</tr>
<tr class="even">
<td>Initial condition</td>
<td>V=0 (all domains)</td>
</tr>
<tr class="odd">
<td>Perineurium (sides of each fascicle)</td>
<td><p>Modeled as contact impedance</p>
<p>1149 Ω-m * 0.03 * d<sub>fasc</sub>[m]</p></td>
</tr>
<tr class="even">
<td>Ground (all outer boundaries of the model)</td>
<td>V = 0</td>
</tr>
<tr class="odd">
<td>Point current source (one in each contact)</td>
<td><p>-1 mA</p>
<ul>
<li><p>1 mA</p></li>
</ul></td>
</tr>
</tbody>
</table>

**  
**

**Table S3.**

Default material conductivities.

|               |                              |                        |
| ------------- | ---------------------------- | ---------------------- |
| **Material**  | **Conductivity**             | **References**         |
| silicone      | 10^-12 \[S/m\]               | (*33*)                 |
| platinum      | 9.43 ⨉ 10^6 \[S/m\]          | (*34*)                 |
| endoneurium   | {1/6, 1/6, 1/1.75} \[S/m\]   | **(*35*, *36*)**       |
| epineurium    | 1/6.3 \[S/m\]                | **(*10*, *37*, *60*)** |
| muscle        | {0.086, 0.086, 0.35} \[S/m\] | **(*38*)**             |
| fat           | 1/30 \[S/m\]                 | **(*39*)**             |
| encapsulation | 1/6.3 \[S/m\]                | (*37*)                 |
| saline        | 1.76 \[S/m\]                 | (*40*)                 |
| perineurium   | 1/1149 \[S/m\]               | (*36*, *47*)           |

**Table S4.**

Previously published relationships between fascicle diameter and
perineurium thickness.

|             |                                                              |                |
| ----------- | ------------------------------------------------------------ | -------------- |
| **Species** | **peri\_thk:** \(\mathbf{f}\)**(species, d<sub>fasc</sub>)** | **References** |
| Rat         | peri\_thk = 0.01292\*d<sub>fasc</sub> + 1.367 \[um\]         | (*30*)         |
| Pig         | peri\_thk = 0.02547\*d<sub>fasc</sub> + 3.440 \[um\]         | (*30*)         |
| Human       | peri\_thk = 0.03702\*d<sub>fasc</sub> + 10.50 \[um\]         | (*30*)         |

**  
**

**Table S5.**

Material conductivities used in Arle et al. 2016 (*16*) and ASCENT.

| **Material**  | **Arle et al. 2016** **(*16*)** | **ASCENT**                           |
| ------------- | ------------------------------- | ------------------------------------ |
| Encapsulation | 0.03 \[S/m\]                    | 0.159 \[S/m\]                        |
| Epineurium    | 0.054 \[S/m\]                   | 0.159 \[S/m\]                        |
| Perineurium   | 0.005668 \[S/m\]                | 0.0008703 \[S/m\]                    |
| Endoneurium   | {0.08, 0.08, 0.05} \[S/m\]      | {0.167, 0.167, 0.571} \[S/m\]        |
| Medium        | Fat: 0.04 \[S/m\]               | Muscle: {0.086, 0.086, 0.35} \[S/m\] |

**Table S6.**

Cuff measurements (units: micrometer) for 200, 300, and 400 µm inner
diameter Micro-Leads cuffs.

| Cross-Sectional Measurements | Longitudinal Measurements |      |     |                     |          |             |         |                |               |                 |
| ---------------------------- | ------------------------- | ---- | --- | ------------------- | -------- | ----------- | ------- | -------------- | ------------- | --------------- |
| Cuff                         | \# cuffs measured         | OD   | ID  | ID displacement (x) | Peak (x) | Tangent (x) | Gap (y) | End insulation | Contact width | Contact spacing |
| 200 µm                       | 6 bipolar                 | 1080 | 210 | 135                 | 15       | 175         | 30      | 295            | 590           | 305             |
| 300 µm                       | 12 bipolar, 2 tripolar    | 1190 | 265 | 130                 | 30       | 255         | 40      | 415            | 680           | 390             |
| 400 µm                       | 4 bipolar                 | 1605 | 465 | 325                 | 0        | 200         | 35      | 535            | 745           | 475             |

**Table S7.**

Cuff measurements (units: micrometer) for 100 µm inner diameter
Micro-Leads cuffs.

| Cross Sectional Measurements | Longitudinal Measurements |      |     |                |             |         |                     |                |               |                 |
| ---------------------------- | ------------------------- | ---- | --- | -------------- | ----------- | ------- | ------------------- | -------------- | ------------- | --------------- |
| Cuff                         | \# cuffs measured         | OD   | ID  | Trapezoid base | Tangent (x) | Gap (y) | ID displacement (x) | End insulation | Contact width | Contact spacing |
| 200 µm                       | 6                         | 1060 | 125 | 200            | 85          | 30      | 210                 | 160            | 320           | 150             |!!