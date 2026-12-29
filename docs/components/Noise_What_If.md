# ![](/images/icons/Noise_What_If.png) Noise What If - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Noise%20What%20If%22)

![](/images/components/Noise_What_If-crop.png)

Instant traffic what-if re-evaluation on a Noise Run result that carries a precomputed Acoustic Transfer Matrix: scale traffic flow, override heavy-vehicle percentage or speed, shift fleet EV share or apply a 24-hour diurnal profile without re-cutting terrain sections.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | Solved NoiseResult from Noise Run carrying an Acoustic Transfer Matrix. | `Generic Data` |
| Flow Scale | FlowScale | Uniform multiplier applied to road traffic volume (e.g. 0.5 = half traffic, 2.0 = double). | `Number` |
| Heavy % | HeavyPct | Optional override for heavy-vehicle percentage (0-100 %). Leave unwired to keep baseline fleet mix. | `Number` |
| Speed (km/h) | Speed | Optional representative speed override, km/h (> 0). Leave unwired to keep baseline road speeds. | `Number` |
| EV Share | EV | Light-vehicle electric share override, 0-1 (reduces propulsion noise only). | `Number` |
| Hourly Profile | Profile24 | Optional 24-value hourly traffic multipliers (hours 00..23) controlling Day/Evening/Night shares. | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | Re-evaluated NoiseResult, ready for Noise Map, Building Noise Exposure or Noise Report. | `Generic Data` |
| Lden |  | Updated Lden per receiver, dB(A). | `Number` |
| Lnight |  | Updated Lnight per receiver, dB(A). | `Number` |
| Leq24h |  | Updated 24-hour energy-equivalent level per receiver, dB(A). | `Number` |
| Mean Delta (dB) | MeanDelta | Mean Lden change across all finite receivers relative to the input Result, dB. | `Number` |