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
<p>1 mA</p></td>
</ul></td>
</tr>
</tbody>
</table>


**Table S3.**

Default material conductivities.

|               |                              |                        |
| ------------- | ---------------------------- | ---------------------- |
| **Material**  | **Conductivity**             | **References**         |
| silicone      | 10^-12 \[S/m\]               | (*33*)                 |
| platinum      | 9.43 ⨉ 10^6 \[S/m\]          | (*34*)                 |
| endoneurium   | {1/6, 1/6, 1/1.75} \[S/m\]   | (*35*, *36*)       |
| epineurium    | 1/6.3 \[S/m\]                | (*10*, *37*, *60*) |
| muscle        | {0.086, 0.086, 0.35} \[S/m\] | (*38*)             |
| fat           | 1/30 \[S/m\]                 | (*39*)             |
| encapsulation | 1/6.3 \[S/m\]                | (*37*)                 |
| saline        | 1.76 \[S/m\]                 | (*40*)                 |
| perineurium   | 1/1149 \[S/m\]               | (*36*, *47*)           |

**Table S4.**

Previously published relationships between fascicle diameter and
perineurium thickness.

|             |                                                              |                |
| ----------- | ------------------------------------------------------------ | -------------- |
| **Species** | **peri\_thk:** ***f*(species, d<sub>fasc</sub>)** | **References** |
| Rat         | peri\_thk = 0.01292\*d<sub>fasc</sub> + 1.367 \[um\]         | (*30*)         |
| Pig         | peri\_thk = 0.02547\*d<sub>fasc</sub> + 3.440 \[um\]         | (*30*)         |
| Human       | peri\_thk = 0.03702\*d<sub>fasc</sub> + 10.50 \[um\]         | (*30*)         |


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