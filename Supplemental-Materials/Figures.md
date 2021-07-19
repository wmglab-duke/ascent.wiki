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