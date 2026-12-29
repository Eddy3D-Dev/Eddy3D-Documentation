# ![](/images/icons/PALM_Case.png) PALM Case - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22PALM%20Case%22)

![](/images/components/PALM_Case-crop.png)

Write the PALM-4U case: the static driver (terrain, buildings, tree canopies and the ground surface mosaic, rasterized onto the domain grid) and the _p3d namelist that runs it. Geometry inputs take trees of meshes/Breps; branches are flattened — everything wired belongs to ONE scene. Ground not covered by any input takes the Ground Cover class. The viewport shows the domain, its boundary conditions and the rasterized surface the solver will actually see.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Case Name | Case | The case folder under Working Directory. Empty mints a session name shared by every PALM component on this document. | `Text` |
| Working Directory | Dir | The root the case folder sits under; empty uses ~/Eddy3D/PALM. | `Text` |
| Domain | D | The PALM Domain to rasterize onto. | `Generic Data` |
| Buildings | B | Building solids, roof surfaces, meshes, or PALM Surface (Building) objects; each item, and each separate piece of a joined mesh, becomes one building id. Branches are flattened. | `Generic Data` |
| Trees | Tr | Tree crown volumes (closed meshes/Breps, Outdoor Trees, or Outdoor+ Vegetation Regions); each crown becomes leaf area density between its bottom and top, using each tree's own LAD when Leaf Area Density is unwired. Branches are flattened. | `Generic Data` |
| Terrain | T | Terrain surface (mesh or Brep). Branches are flattened. Empty means flat ground. | `Geometry` |
| Vegetation | V | Ground painted as vegetation (geometry or PALM Surface), using the Vegetation Type when untagged. Branches are flattened. | `Generic Data` |
| Pavement | P | Ground painted as pavement (streets, plazas — geometry or PALM Surface). Branches are flattened. | `Generic Data` |
| Water | W | Ground painted as water (geometry or PALM Surface). Branches are flattened. | `Generic Data` |
| Land Cover | LC | PALM Land Cover patches (OSM), Site Context / Land Cover Roughness ground zones, or PALM Surface objects. Painted below explicit geometry. Branches are flattened. | `Generic Data` |
| Surfaces | Surf | Tagged PALM Surface features (Building, Vegetation, Pavement, Water, Tree, Soil), City Surface Layers (auto-classified via eddy3d:kind), Site Context Ground Zones / Water Terrain, or Land Cover Roughness Ground Zones. Branches are flattened. | `Generic Data` |
| Building Type | BT | Fallback PALM building_type for untagged buildings: construction era and use drive the wall, roof and window properties the urban surface model applies. | `Text` |
| Vegetation Type | VT | Fallback class for untagged ground wired into Vegetation. | `Text` |
| Pavement Type | PT | Fallback class for untagged ground wired into Pavement. | `Text` |
| Water Type | WT | Fallback class for untagged ground wired into Water. | `Text` |
| Ground Cover | G | What UNCLAIMED ground becomes — always a vegetation class, because unpainted urban ground is far more often grass than asphalt; paint pavement, never assume it. | `Text` |
| Soil Type | ST | Fallback PALM soil_type under vegetation and pavement cells without a PALM Surface soil override — drives the soil column's heat and moisture transport. | `Text` |
| Leaf Area Density | LAD | Fallback or per-crown leaf area density written inside tree crowns (m² m⁻³). Wire a single value or a per-crown list/tree (e.g. Site Context / City Surface Leaf Area Density). Branches are flattened. | `Number` |
| Settings | S | PALM Settings — duration, wind, temperature, outputs. Written into the _p3d beside the driver, so a settings change needs a re-Write before it can reach a run. Empty writes the defaults (2 h, 3 m/s westerly, comfort on). | `Generic Data` |
| Write | Wr | Rasterize and write the static driver and the _p3d namelist into the case's INPUT folder. | `Boolean` |
| Clear | Cl | Delete this case's PALM artifacts — the JOBS tree (driver, namelist, results, monitoring), the live-run tmp tree and the launch script. The case folder itself and anything else in it are left alone. Refused while a run looks active. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Driver | Dr | The written case (driver path + namelist + contents summary). Feed to PALM Run. | `Generic Data` |
| Path | P | Where the driver was written. | `Text` |
| Report | R | What was rasterized: cell counts per class, terrain shift, the boundary conditions and the forcing, and anything skipped. | `Text` |
| Namelist | Nl | The _p3d this case writes, as text — the same string that goes to disk on Write. | `Text` |
| Domain Box | Box | The simulation domain as a box in model space. | `Box` |