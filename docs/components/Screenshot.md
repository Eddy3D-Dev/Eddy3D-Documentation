# ![](/images/icons/Screenshot.png) Screenshot - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Screenshot%22)

![](/images/components/Screenshot-crop.png)

Save the active Rhino viewport as high-resolution PNGs from standard views or Rhino Named Views: top, four isometrics, eight perspectives, or any saved Named Views ticked or wired on Views. Wire Timestamps to batch-capture multiple instants with a corner badge. Every view is framed on the bounding box of the wired Geometry with the same Margin, so the pictures of two design variants line up when the same geometry frames both. Uses the viewport's current display mode on a white background, without grid or axes; right-click for a transparent background, the clay look or outlines on the wired Geometry, and a north arrow. A legend on the canvas is also saved on its own, as <Name>_Legend_<Size>.png. Your own view is restored afterwards.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Case |  | The case or study the pictures belong to: they are written to a Screenshots folder in its working directory. A full folder path works too; any other text is taken as the project's name and names the pictures. Empty = Eddy3D/Screenshots in your home folder. | `Generic Data` |
| Folder |  | Custom output folder, as a full path; overrides the Case's working directory. | `Text` |
| Name |  | File name prefix: <Name>_<View>_<Size>.png, the size by its name (4K, 8K, A3...). Empty = the wired Case's folder name, else the name of this Grasshopper file, else the Rhino file's. A file of the same name is replaced, so a re-run updates the set. | `Text` |
| Geometry | Geo | What to frame: every view fits this geometry's bounding box plus the Margin. Wire the SAME geometry (the site, or a box around it) for every variant you want to compare. | `Geometry` |
| Views |  | Views to save; tick presets or All Named Views, or wire a Rhino Named View name. Isometrics are parallel projections; perspectives look down 30° through a 50 mm lens. | `Text` |
| Size |  | Image size in pixels. Width and Height override it. | `Text` |
| Width |  | Image width in pixels; overrides Size. | `Integer` |
| Height |  | Image height in pixels; overrides Size. | `Integer` |
| Margin |  | Border around the framed geometry, in percent of the image's shorter side — the same number of pixels on all four edges. | `Number` |
| Timestamps | Times | Optional timestamp or condition labels (e.g. from Deconstruct Shadow's Instants output) to batch-save one PNG per view × timestamp with a corner badge. | `Text` |
| Run |  | Save the pictures. Edge-triggered: a click, or a wired value turning true, saves once. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Files |  | The PNGs written by the last run: the views in Views order, then one per legend. | `Text` |