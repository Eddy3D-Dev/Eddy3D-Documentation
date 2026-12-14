# ![](/images/icons/Import_GIS_Layer.png) Import GIS Layer - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Import%20GIS%20Layer%22)

![](/images/components/Import_GIS_Layer-crop.png)

Reads a GeoJSON (.geojson/.json), a Shapefile (.shp with its .dbf and .prj beside it) or a GeoPackage (.gpkg) layer and places its features on the site: metres east/north of the site's latitude/longitude, the frame Site Context and City Surface build in. Shapefiles in WGS 84, a UTM zone, Lambert-93, RD New, LV95, British National Grid, LAEA Europe, Web Mercator and a few other national systems are projected back; any other system is refused by name — re-export it as GeoJSON. Each feature is one branch: its outlines in Curves (polygon rings closed, holes included), its points in Points, its attributes in Values (one per Fields entry, as text). Radius keeps only what reaches the site, and a GeoPackage's spatial index then reads only that part of a national file. File also takes the address of an ArcGIS REST service (…/FeatureServer or …/MapServer, as city open-data portals publish them): Layers lists its layers, Layer picks one, and Radius asks the service only for what meets the site.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| File |  | Path of the .geojson, .json, .shp or .gpkg to read, or the https address of an ArcGIS REST service (…/FeatureServer or …/MapServer, with or without a layer number). | `Text` |
| Latitude | Lat | Latitude of the SITE (WGS84, degrees) — the point the Anchor plane maps to. Optional: without Latitude and Longitude the document's Earth Anchor Point is used. | `Number` |
| Longitude | Lon | Longitude of the SITE (WGS84, degrees). | `Number` |
| Class Field | Field | The attribute whose value classifies each feature (a zone code, a land-use type). Optional; Classes stays empty without it. | `Text` |
| Anchor | Plane | Model-space plane the site's latitude/longitude maps to (X = east, Y = north). Optional; default is the world XY origin, or the Earth Anchor Point's model point and north when the site comes from it — the same placement as Site Context. | `Plane` |
| Layer |  | The GeoPackage or service layer to read (its name, as Layers lists them; a service also takes the layer's number). Optional; default the file's first feature layer, or the layer the service address names. GeoJSON and Shapefiles hold one layer and ignore it. | `Text` |
| Radius | R | Half-size (m) of the square round the site to keep: a feature whose extent reaches it is kept whole, the rest left out — the square Site Context's Radius covers. A GeoPackage with a spatial index reads only those features from disk. A service is asked only for those too. Optional; unset reads the whole layer (a service: its first 50,000 features). | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Curves | Crv | Each feature's outlines and lines, one branch per feature (empty for a point feature). | `Curve` |
| Points | Pts | Each feature's points, one branch per feature (empty for a line or polygon feature). | `Point` |
| Fields |  | The layer's attribute names. | `Text` |
| Values |  | Each feature's attributes as text, one per Fields entry, one branch per feature. | `Text` |
| Classes | Class | Each feature's Class Field value, in feature order. | `Text` |
| Report |  | The coordinate system read, the feature count, the layer's extent around the site, and anything left out. | `Text` |
| Layer Outlines | Layer | Every polygon's outer ring, flat and smallest first, holes dropped: City Surface's Layer Outlines. Smallest first puts a zone that sits in another's hole ahead of it, since City Surface places each outline minus what is placed already. | `Curve` |
| Layer Names | Names | Class Field value per Layer Outlines entry (the file's name without a Class Field): City Surface's Layer Names. City Surface paints each class in a colour of its own. | `Text` |
| Legend Names | Legend | Each class once, in Layer Names order: the Tags of Grasshopper's Legend. | `Text` |
| Legend Colours | Colours | The colour City Surface paints each Legend Names class in: the Colours of Grasshopper's Legend. | `Colour` |
| Layers |  | Every feature layer the file holds (a GeoPackage can hold several): the names Layer takes. | `Text` |