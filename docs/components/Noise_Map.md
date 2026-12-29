# ![](/images/icons/Noise_Map.png) Noise Map - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Noise%20Map%22)

![](/images/components/Noise_Map-crop.png)

Unpacks a solved Noise Run or Noise What If result into Values, Points, an Analysis Mesh, the 35-85 dB(A) EU END Range and Metric name for Flex Legend (or Scalar Field Viewer). Pick Lden or a single period and filter to All, Ground, Facades or Roofs. Lden (L_den) is the day-evening-night level of the EU Environmental Noise Directive 2002/49/EC: the long-term A-weighted level in dB(A) over a whole day, with the 4 h evening counted +5 dB and the 8 h night +10 dB (the day is 12 h), so night and evening noise weigh more than their hours.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | The solved NoiseResult from Noise Run or Noise What If. | `Generic Data` |
| Metric |  | Which level to extract: Lden, or one period (Lday 12 h, Levening 4 h, Lnight 8 h). Lden (L_den) is the day-evening-night level of the EU Environmental Noise Directive 2002/49/EC: the long-term A-weighted level in dB(A) over a whole day, with the 4 h evening counted +5 dB and the 8 h night +10 dB (the day is 12 h), so night and evening noise weigh more than their hours. | `Text` |
| Surface |  | Which receiver surfaces to include: All receivers, or only Ground, Facades or Roofs. | `Text` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Values |  | Sound pressure level per selected receiver, dB(A), for Flex Legend's Values input. | `Number` |
| Points |  | Receiver positions on the terrain, walls and roofs, aligned with Values. | `Point` |
| Analysis Mesh | Mesh | Connected receiver surface mesh for Flex Legend's Analysis Mesh input. | `Mesh` |
| Range |  | Standard 35 to 85 dB(A) EU END mapping range for Flex Legend's Range input. | `Domain` |
| Metric |  | Metric preset name (e.g. 'Noise (Lden)') for Flex Legend's Metric Type input. | `Text` |