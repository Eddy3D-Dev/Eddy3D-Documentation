# ![](/images/icons/Railways_From_OSM.png) Railways From OSM - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Railways%20From%20OSM%22)

![](/images/components/Railways_From_OSM-crop.png)

Railway, light-rail, tram and metro tracks around a site from OpenStreetMap, as Rail Sources with service-type traffic defaults, posted maxspeed, bridge/viaduct flags and curve-radius squeal estimates. Override tracks that matter with Rail Source.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Latitude | Lat | Site latitude, decimal degrees — the model origin. | `Number` |
| Longitude | Lon | Site longitude, decimal degrees. | `Number` |
| Radius |  | Half-size of the window fetched around the site, m. Default 500 m catches nearby rail corridors. | `Number` |
| Fetch |  | Fetch railway tracks from OpenStreetMap (Overpass). Cached windows load immediately from disk; right-click and choose 'Refresh from OpenStreetMap' to re-download. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Sources |  | One railway source per track, for Noise Run. | `Generic Data` |
| Tracks |  | The track centrelines in metres east/north of the site. | `Curve` |
| Log |  | What was read, what was skipped, and where the answer came from. | `Text` |