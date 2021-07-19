The perineurium is a thin highly resistive layer of connective tissue
and has a profound impact on thresholds of activation and block. Our
previous modeling work demonstrates that representing the perineurium
with a thin layer approximation (Rm = rho\*peri\_thk), rather than as a
thinly meshed domain, reduces mesh complexity and is a reasonable
approximation ([27](https://github.com/wmglab-duke/ascent/wiki/References)). Therefore, perineurium can be modeled with a thin
layer approximation (except with “peanut” fascicles; see an example in
Fig. 2), termed “contact impedance” in COMSOL (if ***Model’s***
`“use_ci”` parameter is true), which relates the normal component of
the current density through the surface
![f5] to the drop in electric
potentials ![f3] and the sheet resistance ![f4]:

![f1]

The sheet resistance ![f4] is defined as the sheet thickness
![f6] divided by the material bulk conductivity ![f7] :

![f2]

Our previously published work quantified the relationship between fascicle diameter and perineurium thickness ([21](https://github.com/wmglab-duke/ascent/wiki/References)) (Table A).

Table A. Previously published relationships between fascicle diameter and
perineurium thickness.

| **Species** | **peri\_thk:** ***f*(species, d<sub>fasc</sub>)** | **References** |
| ----------- | ------------------------------------------------------------ | -------------- |
| Rat         | peri\_thk = 0.01292\*d<sub>fasc</sub> + 1.367 \[um\]         | (*30*)         |
| Pig         | peri\_thk = 0.02547\*d<sub>fasc</sub> + 3.440 \[um\]         | (*30*)         |
| Human       | peri\_thk = 0.03702\*d<sub>fasc</sub> + 10.50 \[um\]         | (*30*)         |


The “rho\_perineurium” parameter in ***Model*** can take either of two
modes:

  - “RHO\_WEERASURIYA”: Conductivity value changes the perineurium
    conductivity value for the frequency of electrical stimulation (for
    a single value, not a spectrum, defined in ***Model*** as
    “frequency”) and temperature (using a Q10 adjustment, defined in
    ***Model*** as “temperature”) based on measurements of frog sciatic
    perineurium ([27,57](https://github.com/wmglab-duke/ascent/wiki/References)). The equation is defined in
    `src/core/Waveform.py` in the `rho_weerasuriya()` method.

  - “MANUAL”: Conductivity value assigned to the perineurium is as
    explicitly defined in either `materials.json` or ***Model*** without
    any corrections for temperature or frequency.


[f1]: https://chart.apis.google.com/chart?cht=tx&chl=\vec{n}\cdot\vec{J_{1}}=\frac{1}{\rho_{s}}(V_{1}-V_{2})
[f2]: https://chart.apis.google.com/chart?cht=tx&chl=\rho_{s}=\frac{d_{s}}{\sigma_{s}}
[f3]: https://chart.apis.google.com/chart?cht=tx&chl=(V_{1}-V_{2})
[f4]: https://chart.apis.google.com/chart?cht=tx&chl=(\rho_{s})
[f5]: https://chart.apis.google.com/chart?cht=tx&chl=(\vec{n}\cdot\vec{J_{1}})
[f6]: https://chart.apis.google.com/chart?cht=tx&chl=(\d_{s})
[f7]: https://chart.apis.google.com/chart?cht=tx&chl=(\sigma_{s})