# ![](/images/icons/MRT_Scene.png) MRT Scene - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22MRT%20Scene%22)

![](/images/components/MRT_Scene-crop.png)

Assembles tagged surfaces + sensors into a radiation model, builds the sky dome, and solves probe-to-polygon view factors. Feed the VF Model to SurfaceTemp (EnergyPlus) and/or MRT Solve. The sweep is the expensive part of an MRT run — solving it once here lets the downstream stages re-run without repeating it. Method: Dogan, Kastner & Mermelstein (2021), Building and Environment 196:107762, doi:10.1016/j.buildenv.2021.107762.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Surfaces | S | Tagged radiation surfaces (MRT Surface). Branches are flattened — everything wired here forms one scene. | `Generic Data` |
| Sensors | P | Sensor probes (MRT Sensors). Branches are flattened. | `Generic Data` |
| Sky Dome Subdivisions | SkyDiv | Resolution of the internal MRT sky hemisphere, as a SUBDIVISION LEVEL: the dome has 6 x 4^level faces, half of them above the horizon. Higher levels smooth the view factors but cost time on every probe; 5 (3072 patches) is ample for MRT. | `Text` |
| Fidelity | Fid | How much of the occlusion raycasting to spend. Balanced (default): polygons whose view factor is below 5e-5 are assumed visible instead of raycast — each such polygon can shift the normalized result by less than that, and the sweep runs several times faster. Fast: same idea at 2e-4, and the sky dome is capped at 768 patches (level 4) — the dome only refines the probe-specific sky view fraction, which 768 patches already pin to ±0.02 of the 3072-patch answer. Quick iteration on big models. Reference: every contribution above the 1e-5 floor is raycast (the original behavior). Use for the final run when publishing numbers. Sky patches are always raycast at every fidelity. | `Text` |
| Engine | Eng | The device for view-factor geometry and occlusion rays. The Log output identifies the device that ran. Auto uses OpenCL for geometry, surface rays and sky rays when available, then tries Embree and the managed BVH. GPU requests the same OpenCL sweep. A CPU fallback raises a warning. Embree uses native CPU rays. BVH uses the managed CPU ray tracer. GPU geometry is float; measured within 2e-6 per view factor of the CPU's at Reference fidelity. | `Text` |
| Run | R | Solve view factors. A wired True reuses matching results. Click Run to solve again. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| VF Model | VF | The assembled radiation model with solved view factors. Feed to SurfaceTemp (EnergyPlus) and MRT Solve. | `Generic Data` |
| Sky Dome | D | The sky dome mesh (preview). | `Mesh` |
| Log |  | Run stages, device used, OpenCL chunks and timings, CPU fallback reasons and cache hits. | `Text` |
| Polygons | Polys | The radiation polygons the model is solved on (preview): one face per polygon, exactly the faces of the meshes wired into Surfaces, without the sky. Coloured by surface type — Building, Ground, Vegetation, Tree, Water — with each face shaded slightly differently so single polygons can be told apart. View factors, shading and the EnergyPlus model all scale with this count. | `Mesh` |