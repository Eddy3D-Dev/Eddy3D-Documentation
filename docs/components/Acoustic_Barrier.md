# ![](/images/icons/Acoustic_Barrier.png) Acoustic Barrier - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Acoustic%20Barrier%22)

![](/images/components/Acoustic_Barrier-crop.png)

A thin acoustic screen or noise wall along a polyline for Noise Run: its height above the draped ground (or a fixed top elevation) and face absorption coefficient (0 = reflective, 1 = fully absorptive). Wire Barriers into Noise Run.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Curves |  | Barrier alignment curves or polylines, one curve per barrier, in metres. | `Curve` |
| Height |  | Barrier height above the draped terrain, m. One value per barrier or one for all. | `Number` |
| Top Elevation | TopZ | Optional fixed crown elevation, m. When unwired, top follows terrain + Height. | `Number` |
| Absorption | Alpha | Sound absorption coefficient of the barrier face, 0 (reflective) to 1 (fully absorptive). | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Barriers |  | Acoustic barrier definitions, for Noise Run. | `Generic Data` |