# ![](/images/icons/Rail_Source.png) Rail Source - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Rail%20Source%22)

![](/images/components/Rail_Source-crop.png)

A railway track as a CNOSSOS-EU dual-height line source (0.5 m rolling/track and 4.0 m traction/aerodynamic): its centreline, service type, daily train count, night share, speed and bridge flag. Curve squeal is added automatically from track curvature.  Method: Commission Directive (EU) 2015/996 (2015), Official Journal of the European Union L 168/1, Annex II, https://eur-lex.europa.eu/eli/dir/2015/996/oj; Bocher et al. (2019), ISPRS International Journal of Geo-Information 8(3):130, doi:10.3390/ijgi8030130.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Tracks |  | Track centrelines, one curve per track, in metres with z at the rail head. | `Curve` |
| Type |  | Service type preset supplying default speed, train length, day/evening/night split and rolling/traction emission spectra. | `Text` |
| Daily Trains | Trains | Total trains per day in both directions. One value per track or one for all. | `Number` |
| Night Share | Night | Share of daily trains running at night (23-07), 0-1. Remaining trains split 78/22 between day and evening. | `Number` |
| Speed |  | Representative speed, km/h. 0 uses the selected Type preset speed. | `Number` |
| Bridge |  | True when the track runs on a bridge or viaduct (+4 dB low-frequency structural radiation). | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Sources |  | One railway line source per track, for Noise Run. | `Generic Data` |