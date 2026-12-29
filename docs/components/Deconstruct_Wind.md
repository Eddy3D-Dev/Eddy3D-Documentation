# ![](/images/icons/Deconstruct_Wind.png) Deconstruct Wind - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Deconstruct%20Wind%22)

![](/images/components/Deconstruct_Wind-crop.png)

Probe-specific statistics, per-hour values, a colored probe mesh and an inline legend from an annual wind field or Annual VAF object, without putting the full 8760-hour year on the canvas.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Wind Field | W | Annual field object from the VAF component — its Wind Speed output (m/s) or its Annual VAF output (dimensionless factors). One item, probes × hours. | `Generic Data` |
| HOY |  | Hour(s) of year (1-8760) to restrict to. Leave unconnected for the whole year. Statistics are reduced over exactly these hours, so a July-afternoon list gives July-afternoon wind — no re-solve needed. | `Integer` |
| Statistic | Stat | Value used to color the probe mesh, scale the legend and fill the Statistic output (zoom in and add it with the +): the Mean, Min, Max, or 5th / 95th percentile (P5, P95) of each probe's series over the selected hours. Defaults to Mean. | `Text` |
| Radius |  | Half-width of each colored square centered on a probe point. | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Mean | Avg | Mean value per probe over the selected hours — the annual average when HOY is unconnected. | `Number` |
| Values | V | The field at each selected hour — one branch per HOY, each holding every probe's value {hoy}(probe count). Populated ONLY when HOY is connected; with HOY unconnected this would be the entire year, which is the tree this component exists to avoid. | `Number` |
| Mesh |  | Colored probe mesh for the selected statistic. Requires the field to carry probe positions (wire Points into the VAF component). One square face per probe, in the order of Points (face i is probe i); a probe with no value stays in grey. | `Mesh` |