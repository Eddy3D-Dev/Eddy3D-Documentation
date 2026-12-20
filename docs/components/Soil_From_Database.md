# ![](/images/icons/Soil_From_Database.png) Soil From Database - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Soil%20From%20Database%22)

![](/images/components/Soil_From_Database-crop.png)

Looks up surface soil texture, NRCS Hydrologic Soil Group (A–D) and Green-Ampt hydraulic properties from open surveys without an API key: USDA-NRCS SSURGO inside the US (expanding outside mapped 'Urban land' footprints automatically) and ISRIC SoilGrids v2.0 globally.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Latitude | Lat | Site latitude in decimal degrees (WGS 84). Optional when Weather is connected. | `Number` |
| Longitude | Lon | Site longitude in decimal degrees (WGS 84). Optional when Weather is connected. | `Number` |
| Weather | W | Optional EPW path or Weather object; provides Latitude/Longitude when not typed directly. | `Generic Data` |
| Radius | Rad | Search radius around the site pin in metres (auto-expands to 1,500 m inside mapped Urban land). | `Number` |
| Fetch |  | Query the open soil database. Cached windows load immediately from disk; right-click and choose 'Refresh soil database' to re-download. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Soil Name | Soil | USDA soil texture class name (e.g. Sandy loam), ready for Runoff Zones. | `Text` |
| Soil Group | Group | NRCS Hydrologic Soil Group (A, B, C or D), ready for Land Cover Runoff. | `Text` |
| Ksat |  | Saturated hydraulic conductivity (mm/h). | `Number` |
| Suction | Psi | Green-Ampt wetting-front suction head (mm). | `Number` |
| Texture | Tex | Sand / silt / clay fractions (%). | `Text` |
| Report | Rep | Database source, soil series, hydrologic group and notes. | `Text` |