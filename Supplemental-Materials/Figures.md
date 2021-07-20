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





![Inline image](uploads/140d3e9696048ceabd3321cc26941efc/Picture19.jpg)

**Fig. S18.**
Examples of “preset” cuffs commonly used in preclinical and clinical studies. Cuffs are assembled using part primitives from Fig. S19 and Fig. S20. Custom cuff electrodes can be created from existing or new part primitives.



