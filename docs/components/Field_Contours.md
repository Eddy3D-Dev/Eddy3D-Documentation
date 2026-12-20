# ![](/images/icons/Field_Contours.png) Field Contours - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Field%20Contours%22)

![](/images/components/Field_Contours-crop.png)

Extracts 3D iso-contour polylines and label anchor points from any scalar result field (wind speed, UTCI, daylight, noise dB(A), stormwater depth or time-to-dry) over Points or a Mesh.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Points | Pts | Analysis sample points (one per value). Ignored when Mesh is provided with matching vertices or faces. | `Point` |
| Mesh |  | Optional triangulated analysis mesh (vertices or faces matching Values). | `Mesh` |
| Values | Val | One scalar value per point (or per vertex / face on Mesh). Non-finite values are skipped cleanly. | `Number` |
| Levels | Lvl | Iso-levels to extract (e.g. 55, 60, 65 dB or 0.05, 0.15 m depth). Empty auto-picks 5 interior levels. | `Number` |
| Cell Size | Cell | Optional XY grid spacing in metres when building contours from Points. Leave 0 to infer automatically. | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Contours | Crv | Extracted 3D contour polylines, one branch per iso-level. | `Curve` |
| Levels | Lvl | Numeric iso-levels actually extracted. | `Number` |
| Label Points | LabPt | Midpoint of the longest contour per iso-level, for Text Tag 3D placement. | `Point` |
| Label Texts | LabTxt | Formatted scalar value text per iso-level branch. | `Text` |