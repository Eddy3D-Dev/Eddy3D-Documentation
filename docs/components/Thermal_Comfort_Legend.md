# ![](/images/icons/Thermal_Comfort_Legend.png) Thermal Comfort Legend - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Thermal%20Comfort%20Legend%22)

![](/images/components/Thermal_Comfort_Legend-crop.png)

Color UTCI, PET, NOAA Heat Index, WBGT (Japanese heat-stroke guideline bands) or SET* temperatures by their thermal-stress categories, or a comfort share by its own bands, and create a matching legend.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Values |  | Either a UTCI Result object (the whole solved year — this component then reduces it per Statistic and HOY, and takes its probe points automatically), or a plain list of values: UTCI, PET or Heat Index temperatures, or a comfort share in percent. For a plain list, set Metric to match — a percentage drawn on the UTCI temperature scale is silently wrong rather than empty. | `Generic Data` |
| Plane |  | Legend base plane. | `Plane` |
| Size |  | Width of each legend color block. | `Number` |
| Mesh |  | Optional mesh to color with the UTCI values. Supports one value per face or per vertex. | `Mesh` |
| Ground Surface | Ground | Optional ground geometry. The legend sits beside its right edge. | `Geometry` |
| Offset |  | Gap between the right edge of the ground and the legend. | `Number` |
| Smooth Colors | Smooth | Use a continuous UTCI color ramp. Face values remain unchanged; vertex-based inputs interpolate naturally across the mesh. When the legend is scaled to actual values (right-click), this blends the ramp instead of quantizing it into discrete bands. | `Boolean` |
| Circle Radius | Radius | Radius of each colored UTCI sensor disk. | `Number` |
| Sensor Points | Points | Optional UTCI sensor points. When their count matches UTCI, one colored disk is created per point; the Mesh face/vertex count does not need to match. | `Point` |
| Scale |  | Uniform scale factor for the legend bar, label spacing, and centered text. | `Number` |
| Metric |  | Which band scale to draw. UTCI, PET (Temperate), PET (Humid), Heat Index, WBGT and SET* are temperature scales and accept the Metric Type output of Thermal Comfort directly; Comfort % / Comfort Autonomy, Weighted Autonomy, Thermal Stress, Cold % and Hot % draw autonomy metrics from Comfort Autonomy or Deconstruct UTCI. | `Text` |
| Color Scale | Scale | Comfort bins: the fixed thermal-stress bands, so colours are comparable between studies. Actual values: the palette spread across this field's own minimum and maximum, with numeric labels — what makes a study that sits inside ONE band readable instead of a single flat colour. | `Text` |
| Statistic | Stat | Which number to draw when Values is a UTCI Result: Comfort % (OTCA), Weighted Comfort %, Thermal Stress (ΔT_ave), Cold %, Hot %, or Mean / Min / Max / P5 / P95 UTCI over the selected hours. Ignored for a plain list. | `Text` |
| HOY |  | Hour(s) of year (1-8760) to reduce a UTCI Result over. Unconnected means the whole year. Ignored for a plain list. | `Integer` |
| Legend Text | Text | Viewport shows camera-facing labels and reveals details as you zoom in. Text Objects previews bakeable model text. Both shows viewport labels and provides the same bakeable output with its duplicate preview hidden. | `Text` |
| Range |  | Optional value range the palette spans, instead of this field's own minimum and maximum — wire one Range into several legends (or another legend's Range output) and their colours mean the same values. Wiring it draws the Actual values scale whatever Color Scale says; values outside it take the end colours. | `Domain` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Colors |  | Color drawn for every input value: the thermal-stress category color, or the ramp color when the legend is scaled to actual values. | `Colour` |
| Categories |  | Thermal-stress category for every UTCI value. | `Text` |
| Legend Mesh | LM | Legend bar: one block per thermal-stress category, or a value ramp when scaled to actual values. | `Mesh` |
| Label Points | LP | Text anchors for the metric title followed by each legend block or tick. | `Point` |
| Labels |  | Metric title followed by its ranges and thermal-stress labels, or by its numeric ticks when scaled to actual values. | `Text` |
| UTCI Mesh | UM | Colored sensor disks for face-based UTCI data, or a colored mesh for vertex-based data. | `Mesh` |
| Centered Labels | Text | Centered metric title and thermal-stress label text. | `Geometry` |
| Range |  | The range the palette spans when scaled to actual values: the Range input, or the field's own minimum and maximum. Empty on the comfort bins. | `Domain` |