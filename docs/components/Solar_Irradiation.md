# ![](/images/icons/Solar_Irradiation.png) Solar Irradiation - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Solar%20Irradiation%22)

![](/images/components/Solar_Irradiation-crop.png)

Cumulative incident solar energy per point in kWh/m² — beam plus sky plus ground reflection, with every sun traced under an isotropic sky, or a cumulative Perez sky (Radiance's gendaymtx dome, one ray per patch), or the same sky path-traced with reflections between surfaces in passes that sharpen the map. An interactive preview, not the MRT path. Method: Perez et al. (1993), Solar Energy 50(3):235-245, https://www.osti.gov/biblio/6594681; Subramaniam (2017), Lawrence Berkeley National Laboratory, tutorial (Nov 2017 revision) Ch. 2, App. B, https://www.radiance-online.org/learning/tutorials/matrix-based-methods.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Context | C | Shading geometry: buildings, terrain, canopies. | `Geometry` |
| Points | P | Analysis points. | `Point` |
| Normals | N | Per-point surface normals. Without them every point is treated as HORIZONTAL, which is right for a ground grid and badly wrong for a facade. | `Vector` |
| Weather | W | Weather file: the EPW from Download Weather, or the path of any EPW file. Both the sun's position and the direct/diffuse irradiance for each hour come from this one file. | `Generic Data` |
| HOY | H | Hours of the year to accumulate [1-8760] — wire the Hour Of Year component to name a date and time. Left empty, every DAYLIGHT hour of the year is accumulated, which is the annual total. | `Integer` |
| Timestep | T | Sun samples per hour. 1 is hourly; 10 gives a 6-minute step, which resolves the shadow edge far better (docs/SUN_ANALYSIS.md). The irradiance is still the file's HOURLY value — a finer step refines WHERE the beam lands, not the weather itself. | `Integer` |
| Sky View | SVF | Optional sky view fraction per point, from Sky Exposure. Without it the sky is treated as fully open, which overstates diffuse in any real street. | `Number` |
| Ground Reflectance | GR | Albedo for the ground-reflected term. | `Number` |
| Offset | O | Distance to lift each point off its surface before tracing. The default 0.2 m also clears a kerb foot or an unwelded terrain seam (see Sun Hours). | `Number` |
| North | Nth | Counter-clockwise degrees from the model's +Y axis to true north (Ladybug's convention). The sun is rotated, not the model. | `Number` |
| Canopy | Cn | Optional canopy layers from the Canopy component. Under the Sun + isotropic sky, vegetation attenuates the BEAM only — the isotropic sky term is unaffected, because a canopy that dims the sun also blocks sky, and the sky view fraction already accounts for it if you measured SVF with the canopy in place. Under a cumulative sky it attenuates every sky patch as well, with its leaf season. Geometry wired straight in (a tree mesh) gets the Canopy component's defaults: crowns passing 20 % of the beam, in leaf all year. | `Generic Data` |
| Engine | Eng | Who traces the rays. Auto: the OpenCL GPU when there is one, else the CPU. GPU: the OpenCL GPU; a fallback to the CPU is reported, never silent. CPU: the SIMD BVH on every core. | `Text` |
| Date |  | A report date — equinox (20 Mar), summer solstice (21 Jun) or winter solstice (21 Dec) — accumulates that whole day and overrides HOY. Custom leaves HOY in charge. One component per date feeds the Sun Report. | `Text` |
| Sky |  | Sun + isotropic sky (default): every sun sample traced, the sky an isotropic dome scaled by Sky View. Cumulative sky: the period's Perez all-weather sky and sun binned onto a Tregenza (145) or Reinhart (577, 2305) dome — Radiance's gendaymtx, Ladybug's incident-radiation sky — and ONE ray per patch, the sky's obstruction traced. A year takes 145 rays a point against ~4,400 hourly suns; the price is that each hour's sun is spread over the four nearest patches, so a shadow edge blurs by about a patch (12°, 6°, 3°). Timestep and Sky View are not used by a cumulative sky. Progressive path tracing: the 145-patch sky with up to three reflections between surfaces, as Radiance's rfluxmtx traces it. A noisy map appears at once and sharpens in the background; the strip shows its estimated error, and right-click stops it. Gives Total only; Canopy is not traced. | `Text` |
| Surface Reflectance | Refl | Diffuse reflectance of everything in Context, 0 to below 1. Used by Progressive path tracing only; Ground Reflectance stays the ground around the model, which is unshaded. | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Total | T | Total incident irradiation, kWh/m². | `Number` |