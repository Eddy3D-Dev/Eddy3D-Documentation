# ![](/images/icons/PALM_Settings.png) PALM Settings - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22PALM%20Settings%22)

![](/images/components/PALM_Settings-crop.png)

Steer the PALM-4U run: duration, wind, temperature and outputs. Forcing is idealized: a constant wind, going round through cyclic sides or, with Fresh Air, entering at the upwind side. Comfort switches on radiation and the biometeorology module, whose PET/UTCI/MRT maps are PALM-4U's point.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Duration | T | Simulated hours after spin-up. Two hours settles a street-resolving flow field; a diurnal comfort study wants 24. | `Number` |
| Spinup | Sp | Wall and soil spin-up in hours before the atmosphere starts. 0.5 is a floor for surface temperatures worth reading. | `Number` |
| Output Interval | Oi | Minutes between outputs; also the averaging window for the _av fields. | `Number` |
| Wind Speed | U | Driving wind speed (m/s), applied as a constant geostrophic wind. | `Number` |
| Wind Direction | Dir | Meteorological wind direction in degrees (wind FROM; 270 = westerly). | `Number` |
| Air Temperature | Ta | Near-surface air temperature (°C). | `Number` |
| Humidity | q | Near-surface specific humidity (kg/kg, e.g. 0.008) or relative humidity (%, 1–100, e.g. from Deconstruct Weather — converted to specific humidity at Air Temperature). | `Number` |
| Date Time | Dt | Simulation start, 'YYYY-MM-DD hh:mm:ss +zz' or Calendar Date ('Jun 21 · 14:00'). Drives the sun. | `Text` |
| Slice Height | H | Height above ground of the horizontal result slices (m). 2 m is pedestrian level. | `Number` |
| Output Variables | Out | PALM data_output names, one per item — pick from the catalog or type any name PALM knows. Empty uses the default set: pedestrian-level u/v/w/theta, surface temperature, and PET/UTCI/MRT when Comfort is on. | `Text` |
| Comfort | C | Run radiation and biometeorology (PET, UTCI, MRT maps). Off makes a plain LES — faster, wind only. | `Boolean` |
| Cores | N | MPI ranks for the run. Empty picks them automatically at launch: the container daemon's CPU count (on macOS and Docker Desktop the VM's allotment is the real ceiling), capped so every rank owns a worthwhile patch of the grid. | `Integer` |
| ABL |  | Optional ABL Flow, Uniform Flow, or WRF ABL (IAblBoundary). Wired, its reference speed and wind direction override Wind Speed and Wind Direction. | `Generic Data` |
| Fresh Air | Fresh | Let air enter at the upwind side of the domain and leave at the opposite one. Off, the sides are cyclic: the same air goes round again and again and keeps warming, so design options are hard to compare. The air enters at the side nearest the wind direction, with the same wind at every height and no turbulence of its own. Leave open ground upwind of the first building. Needs an even Cells Z; a multiple of 4 solves best. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Settings | S | The run settings. Feed to PALM Run. | `Generic Data` |
| Summary | Su | What will run, one line each. | `Text` |