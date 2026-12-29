# ![](/images/icons/Mesh_Settings.png) Mesh Settings - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Mesh%20Settings%22)

![](/images/components/Mesh_Settings-crop.png)

Configure mesh refinement, layers, and grading for Eddy3D.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Refinement Box Level | RefLvl | Refinement level inside the refinement box (higher is finer). Optional; default is 2. | `Integer` |
| Building Surface Level | BldgLvl | Refinement level for building surfaces. Optional; default is 2. | `Integer` |
| Building Feature Level | FeatLvl | Refinement level for building edges and corners. Optional; default is 2. | `Integer` |
| Ground Surface Level | GroundLvl | Refinement level for ground/terrain surfaces. Optional; default is 2. | `Integer` |
| Layer Count | Layers | Number of prism layers to add. Optional; default is 4. | `Integer` |
| Add Layers | AddLayers | Enable prism layer addition. Optional; default is false. | `Boolean` |
| Snap |  | Snap the castellated mesh to the input geometry surfaces. Default is true (snapping on). | `Boolean` |
| Grading Strength (Horizontal) | GradXY | Adaptive grading strength in X/Y: 1 = uniform, up to 10 = cells concentrate hard over the building and coarsen toward the domain edges. | `Number` |
| Grading Strength (Vertical) | GradZ | Adaptive grading strength in Z: 1 = uniform, up to 10 = cells concentrate over the building height and coarsen aloft. | `Number` |
| Adaptive Grading | Adaptive | Enable adaptive grading near buildings. Optional; default is true. | `Boolean` |
| Cells Between Levels | nCells | snappyHexMesh nCellsBetweenLevels: how many buffer cells separate two refinement levels. Higher is a gentler transition (and more cells). Optional; -1 keeps the existing behaviour — 8 when Add Layers is on, otherwise the template's 4. | `Integer` |
| Perimeter Surface Level | PerimLvl | Refinement level for the outer ground ring between the inner ground and the domain edge. Lower than the Ground Surface Level saves cells far from the buildings. Optional; -1 uses the Ground Surface Level. | `Integer` |
| Perimeter Layer Count | PerimLayers | Number of prism layers on the outer ground ring; 0 adds none there. Optional; -1 uses the Layer Count. | `Integer` |
| Gap Refinement Levels | GapLvl | How many levels finer than the Building Surface Level to mesh inside narrow gaps between buildings. A gap narrower than about two building cells is otherwise closed and carries no wind. 1 is a good start in a dense district; each level adds cells and memory, and the cell estimate does not count them. Optional; default is 0 (off). | `Integer` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Mesh Settings | MeshSet | Mesh settings for snappyHexMesh and blockMesh. | `Generic Data` |