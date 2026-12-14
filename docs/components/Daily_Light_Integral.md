# ![](/images/icons/Daily_Light_Integral.png) Daily Light Integral - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Daily%20Light%20Integral%22)

![](/images/components/Daily_Light_Integral-crop.png)

Daily Light Integral per point in mol/m²/day — the photosynthetically active photons (400-700 nm) landing on each point per day, averaged over the analysed period.  Shares Solar Irradiation's geometry: beam plus sky (isotropic, or a cumulative Perez dome) plus a ground term, no interreflection. The ground albedo here is a PAR albedo and is much lower than the broadband one. Vegetation is deliberately not accepted — see the Canopy note in the docs. Method: Perez et al. (1993), Solar Energy 50(3):235-245, https://www.osti.gov/biblio/6594681; Subramaniam (2017), Lawrence Berkeley National Laboratory, tutorial (Nov 2017 revision) Ch. 2, App. B, https://www.radiance-online.org/learning/tutorials/matrix-based-methods.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Context | C | Shading geometry: buildings, terrain. A tree crown here blocks the beam COMPLETELY — the Canopy component's transmittance is broadband and cannot be applied to PAR. | `Geometry` |
| Points | P | Analysis points. | `Point` |
| Normals | N | Per-point surface normals. Without them every point is treated as HORIZONTAL, which is right for a planting bed or a green roof and wrong for a facade. | `Vector` |
| Weather | W | Weather file: the EPW from Download Weather, or the path of any EPW file. Both the sun's position and the direct/diffuse irradiance for each hour come from this one file. | `Generic Data` |
| HOY | H | Hours of the year to analyse [1-8760]. Left empty, every DAYLIGHT hour of the year is analysed, which gives the annual mean and the full monthly breakdown. | `Integer` |
| Timestep | T | Sun samples per hour. 1 is hourly; 10 gives a 6-minute step. The irradiance is still the file's HOURLY value — a finer step refines WHERE the beam lands, not the weather itself. | `Integer` |
| Sky View | SVF | Optional sky view fraction per point, from Sky Exposure. Without it the sky is treated as fully open, which overstates diffuse in any real courtyard — and a courtyard is where this metric is usually asked. | `Number` |
| Ground PAR Reflectance | GR | PAR albedo of the ground for the reflected term. NOT the broadband albedo: vegetation absorbs PAR and reflects near-infrared, so grass is near 0.05 in PAR against ~0.23 broadband. Only tilted surfaces see any of it. | `Number` |
| Offset | O | Distance to lift each point off its surface before tracing. The default 0.2 m also clears a kerb foot or an unwelded terrain seam (see Sun Hours). | `Number` |
| North | Nth | Counter-clockwise degrees from the model's +Y axis to true north (Ladybug's convention). The sun is rotated, not the model. | `Number` |
| Conversion | Cv | How broadband shortwave becomes PAR photons — a PAR energy fraction times a quanta-per-joule factor. Logan & Faust (default): 0.45 x 4.48 µmol/J = 0.00726 mol/Wh, the pair behind the published US daily-light-integral maps, calibrated against global horizontal irradiance. Ecological: 0.50 x 4.60 µmol/J, the generic convention used in flux-tower work. Runs about 14% higher. Neither is universal — both assume a daylight spectrum on an unfiltered surface. | `Text` |
| Engine | Eng | Who traces the rays. Auto: the OpenCL GPU when there is one, else the CPU. GPU: the OpenCL GPU; a fallback to the CPU is reported, never silent. CPU: the SIMD BVH on every core. | `Text` |
| Sky |  | Sun + isotropic sky (default): every sun sample traced, the sky an isotropic dome scaled by Sky View. Cumulative sky: each month's Perez all-weather sky and sun binned onto a Tregenza (145) or Reinhart (577, 2305) dome — Radiance's gendaymtx — and ONE ray per patch and month-dome, the sky's obstruction traced, which is what a diffuse-lit courtyard needs. Each hour's sun is spread over the four nearest patches, so a shadow edge blurs by about a patch (12°, 6°, 3°). Timestep and Sky View are not used by a cumulative sky, and a day with no sun counts toward the mean with zero. | `Text` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| DLI |  | Mean daily light integral per point over the analysed period, mol/m²/day. | `Number` |
| Colors | Col | Colour ramp over the mean DLI. | `Colour` |
| Result | Res | The whole solve as one item — the monthly breakdown included. Wire Deconstruct DLI to expand it; twelve months over a large grid is the tree this output exists to avoid putting on the canvas. | `Generic Data` |
| Report | R | Range, days analysed, rays and the assumptions used. | `Text` |