# ![](/images/icons/Noise_Run.png) Noise Run - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Noise%20Run%22)

![](/images/components/Noise_Run-crop.png)

Road and railway traffic noise after CNOSSOS-EU (Directive 2015/996, 2021/1226 coefficients): direct emission and propagation (divergence, air absorption, ground effect, roof/crest diffraction), 1st-order specular facade reflections, and optional weather-weighted favourable propagation summed per octave band and period into Lday, Levening, Lnight and Lden. Lden (L_den) is the day-evening-night level of the EU Environmental Noise Directive 2002/49/EC: the long-term A-weighted level in dB(A) over a whole day, with the 4 h evening counted +5 dB and the 8 h night +10 dB (the day is 12 h), so night and evening noise weigh more than their hours.  Wire Ground from Site Context's Ground Zones (or Land Cover Roughness) for spatially varying land-cover attenuation; leave unwired for hard/paved urban ground (G = 0). Wire Weather (EPW path, Weather record, or wind-from bearing) for directional downward-refraction weighting. Reflections and lateral corner diffraction are toggled on the component's right-click menu.  Method: Commission Directive (EU) 2015/996 (2015), Official Journal of the European Union L 168/1, Annex II, https://eur-lex.europa.eu/eli/dir/2015/996/oj; Bocher et al. (2019), ISPRS International Journal of Geo-Information 8(3):130, doi:10.3390/ijgi8030130.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Sources |  | Road sources (Road Source, Roads From OSM), railway sources (Rail Source, Railways From OSM), and point/line/area emitters. | `Generic Data` |
| Receivers |  | The receiver set from Noise Receivers. | `Generic Data` |
| Buildings | Bldgs | Building solids or meshes: what blocks, diffracts and reflects sound. Branches are flattened. | `Geometry` |
| Terrain |  | Terrain meshes or surfaces. Flat at the lowest building base (z = 0 with no buildings) when unwired. Branches are flattened. | `Geometry` |
| Ground |  | Optional land-cover ground zones (from Site Context's Ground Zones or Zones, or Land Cover Roughness) for spatially varying CNOSSOS ground factor G, or a uniform factor 0..1 ('hard', 'mixed', 'soft'). Unwired = 0 (hard/paved urban ground); unmapped street gaps between polygons also use 0. | `Generic Data` |
| Cell Size | Cell | Raster cell of the scene heightfield, m. 5 m is a quick look on a large site; 1 m resolves ordinary buildings. A wall thinner than a cell is not seen. | `Number` |
| Weather | W | Optional EPW path or Weather record for directional wind-weighted favourable propagation, or a single wind-from bearing (degrees). Unwired = homogeneous conditions. | `Generic Data` |
| Barriers |  | Optional thin acoustic barriers from Acoustic Barrier. | `Generic Data` |
| Foliage |  | Optional 3D vegetation canopy meshes, Breps or extrusions for ISO 9613-2 Annex A attenuation. Branches are flattened. | `Geometry` |
| Engine | Eng | Auto: the OpenCL GPU when one answers, else the CPU. GPU: the GPU, and a fallback to the CPU is reported, never silent. CPU: every core. Same CNOSSOS terms either way; the GPU hands the rare section it cannot decide in single precision back to the CPU. | `Text` |
| Run |  | Solve the map. Works as an inline button or as a wired toggle — with a wire held true, the run relaunches whenever the inputs change. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | The whole run as ONE item, for Noise Map. | `Generic Data` |
| Lden |  | Lden per receiver, dB(A), in receiver order. Lden (L_den) is the day-evening-night level of the EU Environmental Noise Directive 2002/49/EC: the long-term A-weighted level in dB(A) over a whole day, with the 4 h evening counted +5 dB and the 8 h night +10 dB (the day is 12 h), so night and evening noise weigh more than their hours. | `Number` |
| Lnight |  | Lnight per receiver, dB(A). | `Number` |
| Points |  | The receivers as solved, re-seated on the terrain. | `Point` |
| Summary |  | Counts, extremes, timing and the caveats. | `Text` |