# ![](/images/icons/Building_Noise_Exposure.png) Building Noise Exposure - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Building%20Noise%20Exposure%22)

![](/images/components/Building_Noise_Exposure-crop.png)

Evaluates building-level WHO Environmental Noise Guidelines (2018) compliance, EU END quiet-facade availability, exposed buildings and estimated exposed residents from facade receiver levels on a Noise Run or Noise What If result.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | Solved NoiseResult from Noise Run or Noise What If. | `Generic Data` |
| Preset |  | WHO Environmental Noise Guidelines (2018) threshold preset. | `Text` |
| Lden Limit | LdenLim | Optional custom Lden guideline limit, dB(A). Overrides the selected Preset Lden limit. | `Number` |
| Lnight Limit | LnightLim | Optional custom Lnight guideline limit, dB(A). Overrides the selected Preset Lnight limit. | `Number` |
| Area / Person | AreaPerPerson | Assumed gross floor area per resident, m²/person (used to estimate exposed population). | `Number` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Summary |  | Markdown summary of compliance counts and EU END Annex III 5 dB exposure bands. | `Text` |
| CSV |  | Per-building compliance and demographic metrics formatted as invariant CSV. | `Text` |
| Max Facade Lden | MaxLden | Most exposed facade Lden per building, dB(A). | `Number` |
| Quiet Facade | Quiet | True when the building has a quiet facade per EU END criteria. | `Boolean` |
| Exposed Buildings | ExposedBldgs | Number of buildings whose most exposed facade exceeds the Lden limit. | `Integer` |
| Exposed Residents | ExposedResidents | Estimated number of residents in buildings exceeding the Lden limit. | `Number` |
| Exposure |  | Full BuildingExposureSummary object, for Noise Report. | `Generic Data` |