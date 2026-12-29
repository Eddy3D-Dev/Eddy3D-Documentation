# ![](/images/icons/PALM_Surface.png) PALM Surface - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22PALM%20Surface%22)

![](/images/components/PALM_Surface-crop.png)

Tag buildings, vegetation patches, pavements, water bodies, tree crowns, or soil zones with their own PALM-4U PIDS class (and optional Soil Type or Leaf Area Density). Wire any number of PALM Surface components into PALM Case's Surfaces input to assign different types per object while keeping PALM Case's dropdowns as scene-wide fallbacks.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Geometry | Geom | Surface or volume geometry: Meshes, Breps, Extrusions, Surfaces, closed Curves, tree objects (Outdoor Trees / Outdoor+ Vegetation Region), or ground zones. | `Generic Data` |
| Kind |  | Feature kind this geometry represents in the PALM-4U static driver. | `Text` |
| Type |  | PIDS class for the selected Kind. Right-click or click the dropdown to browse the library; accepts a bare id, label text, or full dropdown label. | `Text` |
| Soil Type | Soil | Optional PALM soil_type override beneath Vegetation or Pavement cells (or across Soil zones). 'From Case' inherits PALM Case's Soil Type. | `Text` |
| Leaf Area Density | LAD | Optional leaf area density (m² m⁻³) for Kind = Tree. When empty, uses each tree object's own LAD (or PALM Case's Leaf Area Density for plain geometry). | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Surface | Surf | Tagged PALM-4U feature. Wire into PALM Case's Surfaces input. | `Generic Data` |
| Mesh |  | Combined preview mesh of the tagged geometry. | `Mesh` |