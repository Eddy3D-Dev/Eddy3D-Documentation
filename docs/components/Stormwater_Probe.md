# ![](/images/icons/Stormwater_Probe.png) Stormwater Probe - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Stormwater%20Probe%22)

![](/images/components/Stormwater_Probe-crop.png)

Samples a solved stormwater run at specific XY locations: time-series depth (mm) and speed (m/s) hydrographs across every saved frame, peak depth, estimated time to dry (hours), and whether standing water clears by soil infiltration, open-water evaporation or surface runoff.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result | Res | A Full run from Stormwater Run. | `Generic Data` |
| Points | Pts | Query points on the site where depth hydrographs and dry-out times are evaluated. | `Point` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Times | Time | Saved snapshot timestamps in minutes from the start of the storm. | `Number` |
| Depths | Depth | Standing water depth (mm) over time at each probe point, one branch per point. | `Number` |
| Speeds | Speed | Overland flow speed (m/s) over time at each probe point, one branch per point. | `Number` |
| Peak Depth | PeakD | Maximum ponding depth (mm) recorded at each probe point. | `Number` |
| Time to Dry | DryH | Estimated hours from storm start until standing water clears via infiltration, evaporation, or runoff. | `Number` |
| Mechanism | Mech | Dominant clearance pathway per point (infiltration / evaporation / runoff / trapped). | `Text` |
| Report | Rep | Summary of peak ponding, dry-out duration and dominant removal pathway per probe point. | `Text` |