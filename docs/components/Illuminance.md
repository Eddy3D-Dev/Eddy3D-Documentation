# ![](/images/icons/Illuminance.png) Illuminance - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Illuminance%22)

![](/images/components/Illuminance-crop.png)

Point-in-time or annual daylight illuminance (lux) on room and facade grids from opaque surfaces, glazing transmittance (VLT), and EPW hours or CIE Overcast / Clear skies. Outputs illuminance values for Daylight Factor and annual .ill matrices for Annual Daylight (sDA / ASE).

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Opaque |  | Opaque walls, floors, ceilings, roofs and surrounding buildings (Meshes, Breps or Surfaces). | `Geometry` |
| Reflectance | Refl | Diffuse reflectance [0-1] per Opaque item (or one value for all). Default 0.5. | `Number` |
| Glazing | Glass | Optional window glazing surfaces (Meshes, Breps or Surfaces). | `Geometry` |
| Transmittance | VLT | Visible light transmittance [0-1] per Glazing item (or one value for all). Default 0.65. | `Number` |
| Points | Pts | Analysis sensor points (e.g. from Analysis Grid). | `Point` |
| Normals | Nrm | Optional per-point sensor normals. Empty = straight up (0,0,1). | `Vector` |
| Sky |  | Sky model: Weather (EPW) uses Perez all-weather sky + direct sun; CIE Overcast feeds Daylight Factor; CIE Clear evaluates a standard clear sky. | `Text` |
| Weather | W | Weather file: EPW path from Download Weather or Weather record. Required for Weather (EPW) sky. | `Generic Data` |
| HOY |  | Hours of the year [1-8760] to evaluate. Left empty under Weather (EPW), solves all 8760 hours and writes annual_total.ill / annual_dir.ill for Annual Daylight. | `Integer` |
| Sky Illuminance | Esky | Unobstructed horizontal diffuse illuminance (lux) for CIE Overcast / Clear modes. Default 10000. | `Number` |
| Ground Reflectance | Ground | Exterior ground reflectance [0-1] below the horizon. Default 0.2. | `Number` |
| Engine | Eng | In-House: OpenCL GPU when available, else CPU BVH. CPU: CPU BVH only. | `Text` |
| Run |  | Run the illuminance solve. Edge-triggered; re-runs when inputs change if held true. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Illuminance | Lux | Illuminance (lux) at each sensor, one branch per evaluated hour / sky. | `Number` |
| Colors | Col | Viridis colour ramp per sensor for the first evaluated step (0-3000 lx). | `Colour` |
| Total Matrix | Total | Path to annual_total.ill when an annual Weather (EPW) run finishes; wire into Annual Daylight. | `Text` |
| Direct Matrix | Direct | Path to annual_dir.ill when an annual Weather (EPW) run finishes; wire into Annual Daylight. | `Text` |
| Report | R | Sky, sensor count, illuminance range and engine. | `Text` |