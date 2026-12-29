# ![](/images/icons/PALM_Results.png) PALM Results - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22PALM%20Results%22)

![](/images/components/PALM_Results-crop.png)

Read a PALM output field: one variable, one time frame, as values and a colored mesh over the domain. Variables and times available in the case are listed on every solve.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Case Folder | Dir | The case folder — PALM Run's Case Folder output. Empty uses the document's session case. | `Text` |
| File |  | Which output file to read. Averaged fields are the ones a comfort map wants. | `Text` |
| Variable | Var | The PALM variable to read — pick from the catalog, type any name, or check the Variables output for what the file actually offers. Empty picks the first biometeorology variable present, else the first variable. | `Text` |
| Time |  | Simulated date and time to display ('Latest' shows the last written time step). Click the dropdown to pick from the run's available timestamps, or wire a date/time ('2023-06-21 13:30', '13:30', DateTime) or 0-based frame index. | `Text` |
| Domain | Dom | The PALM Domain OR the Static Driver's Driver output, to place the mesh in model space. Unwired, the mesh sits at the world origin — the spacing always comes from the file itself. | `Generic Data` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Mesh |  | The field as a colored mesh (blue low to red high). Starred variables (tsurf*, bio_pet*, ...) lie on the terrain and roofs, the others on PALM's flat section height above the lowest ground; heights come from the case's static driver. | `Mesh` |
| Values |  | The field row-major, south-west first — one value per mesh face. | `Number` |
| Variables | Vars | Every data variable the file carries. | `Text` |
| Times |  | Simulated date and time of every frame in the file. | `Text` |
| Info |  | File, variable, date/time and range. | `Text` |