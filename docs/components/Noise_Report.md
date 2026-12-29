# ![](/images/icons/Noise_Report.png) Noise Report - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Noise%20Report%22)

![](/images/components/Noise_Report-crop.png)

Assembles a CNOSSOS-EU environmental noise study into a Markdown/CSV summary and a Site Report chapter (IReportContributor) covering period statistics, END 5 dB band shares and optional building exposure compliance. Wire Report to Site Report's Results.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Result |  | Optional NoiseResult from Noise Run or Noise What If. | `Generic Data` |
| Exposure |  | Optional BuildingExposureSummary from Building Noise Exposure. | `Generic Data` |
| Title |  | Chapter and report heading. | `Text` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Report |  | NoiseStudyReport (IReportContributor) — wire into Site Report's Results. | `Generic Data` |
| Markdown |  | Formatted Markdown report summary. | `Text` |
| CSV |  | Invariant CSV band breakdown and optional building exposure table. | `Text` |